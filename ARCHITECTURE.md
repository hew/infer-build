# InferBuild Architecture

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                         User Code                            │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    File Watcher Layer                        │
│  (FSEvents/inotify - monitors all file changes)             │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    AST Parser Pipeline                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │TypeScript│ │   Babel  │ │   SWC    │ │  ESBuild │      │
│  │   AST    │ │   AST    │ │   AST    │ │   AST    │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                   Pattern Detection Engine                   │
│  ┌────────────────────────────────────────────────────┐    │
│  │ Detectors: JSX, CSS, SQL, API, Types, Async, etc.  │    │
│  └────────────────────────────────────────────────────┘    │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Inference Resolution Engine                 │
│  ┌─────────────┐ ┌──────────────┐ ┌──────────────┐        │
│  │ Requirement │ │  Dependency  │ │   Conflict   │        │
│  │   Mapper    │ │   Resolver   │ │   Resolver   │        │
│  └─────────────┘ └──────────────┘ └──────────────┘        │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                     Build Orchestrator                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │  Bundle  │ │Transform │ │ Dev Server│ │   HMR    │      │
│  │  Manager │ │  Manager │ │  Manager  │ │  Manager │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Runtime Feedback Loop                     │
│  (Monitors execution, errors, performance)                  │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. File Watcher Layer

```typescript
interface FileWatcher {
  watch(path: string): Observable<FileChange>
  ignore(patterns: string[]): void
  throttle(ms: number): void
}

class SmartWatcher implements FileWatcher {
  private watchers = new Map<string, FSWatcher>()
  private changeStream = new Subject<FileChange>()
  
  watch(path: string) {
    // Use native file system events for performance
    const watcher = watch(path, { recursive: true })
    
    watcher.on('change', (eventType, filename) => {
      this.changeStream.next({
        type: eventType,
        path: filename,
        content: this.readFileEfficiently(filename)
      })
    })
    
    return this.changeStream.pipe(
      debounceTime(100),
      distinctUntilChanged()
    )
  }
}
```

### 2. AST Parser Pipeline

```typescript
interface ASTParser {
  parse(code: string, file: string): AST
  supports(file: string): boolean
}

class UnifiedParser {
  private parsers: ASTParser[] = [
    new TypeScriptParser(),
    new BabelParser(),
    new SWCParser()
  ]
  
  parse(code: string, file: string): UnifiedAST {
    const parser = this.parsers.find(p => p.supports(file))
    const ast = parser.parse(code, file)
    
    // Convert to unified AST format
    return this.normalize(ast)
  }
  
  private normalize(ast: any): UnifiedAST {
    // Convert different AST formats to unified structure
    return {
      type: 'Program',
      body: this.normalizeNodes(ast.body),
      imports: this.extractImports(ast),
      exports: this.extractExports(ast),
      metadata: this.extractMetadata(ast)
    }
  }
}
```

### 3. Pattern Detection Engine

```typescript
interface PatternDetector {
  name: string
  detect(ast: UnifiedAST): Detection[]
  confidence: number
}

class JSXDetector implements PatternDetector {
  name = 'jsx'
  confidence = 1.0
  
  detect(ast: UnifiedAST): Detection[] {
    const detections: Detection[] = []
    
    walk(ast, (node) => {
      if (node.type === 'JSXElement' || node.type === 'JSXFragment') {
        detections.push({
          type: 'jsx',
          location: node.loc,
          confidence: this.confidence,
          implications: ['needs-react', 'needs-jsx-transform']
        })
      }
    })
    
    return detections
  }
}

class SQLTemplateDetector implements PatternDetector {
  name = 'sql'
  confidence = 0.9
  
  detect(ast: UnifiedAST): Detection[] {
    const detections: Detection[] = []
    
    walk(ast, (node) => {
      if (node.type === 'TemplateLiteral' && 
          node.tag?.name === 'sql') {
        detections.push({
          type: 'sql-template',
          location: node.loc,
          confidence: this.confidence,
          implications: ['needs-database', 'needs-sql-parser'],
          metadata: {
            query: this.extractSQL(node)
          }
        })
      }
    })
    
    return detections
  }
}

class PatternEngine {
  private detectors: PatternDetector[] = [
    new JSXDetector(),
    new SQLTemplateDetector(),
    new CSSImportDetector(),
    new AsyncAwaitDetector(),
    new TypeScriptDetector(),
    new APICallDetector()
  ]
  
  analyze(ast: UnifiedAST): InferenceContext {
    const detections = this.detectors
      .flatMap(d => d.detect(ast))
      .sort((a, b) => b.confidence - a.confidence)
    
    return {
      detections,
      requirements: this.resolveRequirements(detections),
      suggestions: this.generateSuggestions(detections)
    }
  }
}
```

### 4. Inference Resolution Engine

```typescript
interface RequirementResolver {
  resolve(requirements: Requirement[]): Resolution
}

class SmartResolver implements RequirementResolver {
  private knowledgeBase = new KnowledgeBase()
  
  resolve(requirements: Requirement[]): Resolution {
    const dependencies = this.mapToDependencies(requirements)
    const conflicts = this.detectConflicts(dependencies)
    
    if (conflicts.length > 0) {
      return this.resolveConflicts(conflicts, dependencies)
    }
    
    return {
      dependencies: this.optimizeDependencies(dependencies),
      buildConfig: this.generateBuildConfig(requirements),
      runtimeConfig: this.generateRuntimeConfig(requirements)
    }
  }
  
  private mapToDependencies(requirements: Requirement[]): Dependency[] {
    return requirements.flatMap(req => {
      switch(req.type) {
        case 'needs-react':
          return [
            { name: 'react', version: '^18.0.0' },
            { name: 'react-dom', version: '^18.0.0' }
          ]
        case 'needs-database':
          return this.inferDatabaseDeps(req)
        case 'needs-css':
          return this.inferCSSStrategy(req)
        default:
          return []
      }
    })
  }
  
  private inferDatabaseDeps(req: Requirement): Dependency[] {
    // Intelligent database selection based on patterns
    const { metadata } = req
    
    if (metadata?.query?.includes('SELECT')) {
      // SQL database
      if (metadata.query.includes('->')) {
        return [{ name: 'postgres', version: 'latest' }]
      }
      return [{ name: '@libsql/client', version: 'latest' }]
    }
    
    // NoSQL patterns
    if (metadata?.usage?.includes('collection')) {
      return [{ name: 'mongodb', version: 'latest' }]
    }
    
    return []
  }
}
```

### 5. Build Orchestrator

```typescript
class BuildOrchestrator {
  private builders = new Map<string, Builder>()
  private cache = new BuildCache()
  
  async build(context: InferenceContext): Promise<BuildResult> {
    const strategy = this.selectStrategy(context)
    
    switch(strategy) {
      case 'simple':
        return this.simpleBuild(context)
      case 'complex':
        return this.complexBuild(context)
      case 'hybrid':
        return this.hybridBuild(context)
    }
  }
  
  private selectStrategy(context: InferenceContext): BuildStrategy {
    const { requirements, files } = context
    
    // Single file, no dependencies: just transform
    if (files.length === 1 && requirements.length < 3) {
      return 'simple'
    }
    
    // Multiple files, complex dependencies: full build
    if (files.length > 10 || requirements.length > 5) {
      return 'complex'
    }
    
    // Middle ground: smart incremental
    return 'hybrid'
  }
  
  private async simpleBuild(context: InferenceContext) {
    // Fast path: direct transformation
    const transformer = new ESBuildTransformer()
    const result = await transformer.transform(context.mainFile, {
      jsx: context.hasJSX,
      typescript: context.hasTypes
    })
    
    return {
      output: result,
      time: performance.now(),
      strategy: 'simple'
    }
  }
}
```

### 6. Runtime Feedback Loop

```typescript
class RuntimeMonitor {
  private metrics = new MetricsCollector()
  private errors = new ErrorCollector()
  
  monitor(process: ChildProcess): Observable<RuntimeFeedback> {
    return merge(
      this.monitorErrors(process),
      this.monitorPerformance(process),
      this.monitorDependencies(process)
    ).pipe(
      map(event => this.analyzeFeedback(event))
    )
  }
  
  private monitorErrors(process: ChildProcess) {
    return new Observable(observer => {
      process.stderr.on('data', (data) => {
        const error = this.parseError(data.toString())
        
        if (error.type === 'MODULE_NOT_FOUND') {
          observer.next({
            type: 'missing-dependency',
            suggestion: this.suggestDependency(error)
          })
        }
        
        if (error.type === 'SYNTAX_ERROR' && error.message.includes('await')) {
          observer.next({
            type: 'needs-async-transform',
            suggestion: 'Enable top-level await'
          })
        }
      })
    })
  }
  
  private suggestDependency(error: ParsedError): Dependency {
    // Smart dependency suggestion based on error context
    const { module, context } = error
    
    // Did they typo a popular package?
    const suggestion = this.findSimilarPackage(module)
    if (suggestion) return suggestion
    
    // Is it a Node built-in that needs polyfill?
    if (NODE_BUILTINS.includes(module)) {
      return { name: `node:${module}`, type: 'polyfill' }
    }
    
    // Check if it's a missing peer dependency
    return this.checkPeerDependencies(module, context)
  }
}
```

## Key Algorithms

### Pattern Recognition Algorithm

```typescript
function detectPatterns(code: string): Pattern[] {
  const patterns: Pattern[] = []
  const ast = parse(code)
  
  // Multi-pass analysis
  const passes = [
    detectSyntaxPatterns,    // JSX, TypeScript, etc.
    detectImportPatterns,     // CSS, JSON, SQL files
    detectAPIPatterns,        // fetch, axios, GraphQL
    detectFrameworkPatterns,  // React hooks, Vue composition
    detectBuildPatterns       // Environment vars, code splitting
  ]
  
  for (const pass of passes) {
    patterns.push(...pass(ast))
  }
  
  // Confidence scoring based on context
  return patterns.map(p => ({
    ...p,
    confidence: calculateConfidence(p, patterns)
  }))
}
```

### Dependency Resolution Algorithm

```typescript
function resolveDependencies(patterns: Pattern[]): DependencyGraph {
  const graph = new DependencyGraph()
  
  // Build initial graph from patterns
  for (const pattern of patterns) {
    const deps = mapPatternToDependencies(pattern)
    deps.forEach(dep => graph.addNode(dep))
  }
  
  // Resolve version conflicts
  graph.detectCycles()
  graph.resolveVersionConflicts()
  
  // Optimize for minimal install
  graph.deduplicateTransitive()
  graph.selectOptimalVersions()
  
  return graph
}
```

### Build Strategy Selection

```typescript
function selectBuildStrategy(context: BuildContext): Strategy {
  const score = {
    simple: 0,
    bundled: 0,
    streaming: 0
  }
  
  // Score based on project characteristics
  if (context.fileCount < 5) score.simple += 10
  if (context.hasHotReload) score.streaming += 10
  if (context.targetBrowser) score.bundled += 10
  if (context.hasWorkers) score.bundled += 5
  if (context.isLibrary) score.simple += 5
  
  // Return highest scoring strategy
  return Object.entries(score)
    .sort(([,a], [,b]) => b - a)[0][0] as Strategy
}
```

## Performance Considerations

### 1. Incremental Processing
- Only reparse changed files
- Cache AST transformations
- Reuse previous inference results

### 2. Parallel Analysis
- Parse files in worker threads
- Run pattern detectors concurrently
- Parallel dependency resolution

### 3. Smart Caching
```typescript
class InferenceCache {
  private fileCache = new Map<string, CachedInference>()
  private patternCache = new LRU<string, Pattern[]>(1000)
  
  getCached(file: string, hash: string): InferenceResult | null {
    const cached = this.fileCache.get(file)
    if (cached?.hash === hash) {
      return cached.result
    }
    return null
  }
}
```

## Integration Points

### IDE Integration
```typescript
interface IDEProtocol {
  // Real-time inference results
  onInference(callback: (result: InferenceResult) => void): void
  
  // Provide suggestions
  getSuggestions(file: string, position: Position): Suggestion[]
  
  // Explain decisions
  explainInference(file: string): Explanation
}
```

### CI/CD Integration
```typescript
interface CIAdapter {
  // Export static config for CI
  exportConfig(format: 'github' | 'gitlab' | 'jenkins'): Config
  
  // Validate inference decisions
  validate(): ValidationResult
  
  // Generate optimized production build
  productionBuild(): BuildArtifact
}
```

## Extensibility

### Plugin System
```typescript
interface InferPlugin {
  name: string
  
  // Add custom pattern detectors
  detectors?: PatternDetector[]
  
  // Add custom resolvers
  resolvers?: RequirementResolver[]
  
  // Hook into build process
  buildHooks?: {
    preBuild?: (context: BuildContext) => void
    postBuild?: (result: BuildResult) => void
  }
}

// Example plugin
const GraphQLPlugin: InferPlugin = {
  name: 'graphql',
  detectors: [new GraphQLDetector()],
  resolvers: [new GraphQLResolver()]
}
```

## Security Considerations

### Dependency Verification
```typescript
class SecurityValidator {
  async validateDependency(dep: Dependency): Promise<boolean> {
    // Check against known vulnerabilities
    const vulnerabilities = await checkVulnerabilities(dep)
    if (vulnerabilities.critical > 0) return false
    
    // Verify package signatures
    const signature = await verifySignature(dep)
    if (!signature.valid) return false
    
    // Check permissions required
    const permissions = await analyzePermissions(dep)
    return permissions.safe
  }
}
```

## Testing Strategy

### Inference Testing
```typescript
describe('InferenceEngine', () => {
  test('detects React from JSX', () => {
    const code = `export default () => <div>Hello</div>`
    const result = engine.infer(code)
    
    expect(result.requirements).toContain('react')
    expect(result.buildConfig.jsx).toBe('react')
  })
  
  test('infers database from SQL usage', () => {
    const code = `const users = await sql\`SELECT * FROM users\``
    const result = engine.infer(code)
    
    expect(result.requirements).toContain('database')
    expect(result.dependencies).toContainPackage('postgres')
  })
})
```

## Migration Path

### From Existing Build Tools

```typescript
class MigrationAssistant {
  async migrate(projectPath: string): Promise<MigrationResult> {
    // Analyze existing configuration
    const configs = await this.findConfigs(projectPath)
    
    // Extract requirements from configs
    const requirements = this.parseConfigs(configs)
    
    // Generate InferBuild equivalents
    const inference = this.convertToInference(requirements)
    
    // Validate behavior matches
    const validation = await this.validateMigration(
      projectPath,
      inference
    )
    
    return {
      inference,
      validation,
      report: this.generateReport(configs, inference)
    }
  }
}
```