# Contributing to InferBuild

Welcome! InferBuild is a collaborative effort between human developers and AI assistants to reimagine build systems.

## For Human Contributors

### Getting Started

1. **Fork & Clone**
```bash
git clone https://github.com/yourusername/infer-build
cd infer-build
npm install
npm test
```

2. **Find Your Area**
- **Pattern Detection**: Add new pattern detectors
- **Dependency Resolution**: Improve package resolution
- **Performance**: Optimize inference speed
- **Frameworks**: Add framework support
- **Documentation**: Improve examples and guides

3. **Make Changes**
```bash
git checkout -b feature/your-feature
# Make your changes
npm test
git commit -m "feat: add X pattern detection"
git push origin feature/your-feature
```

### What We Need

#### High Priority
- [ ] SWC parser integration for speed
- [ ] Vue SFC pattern detection
- [ ] Docker environment inference
- [ ] Monorepo detection patterns
- [ ] Performance benchmarking suite

#### Pattern Detectors Needed
```typescript
// We need detectors for:
- GraphQL schemas and operations
- gRPC service definitions
- WebAssembly imports
- Web Workers usage
- Service Worker patterns
- Electron app patterns
- React Native patterns
- Database migrations
```

#### Example: Adding a Pattern Detector

```typescript
// src/detectors/graphql.ts
import { PatternDetector, Detection } from '../types'

export class GraphQLDetector implements PatternDetector {
  name = 'graphql'
  
  detect(ast: UnifiedAST): Detection[] {
    const detections: Detection[] = []
    
    // Look for GraphQL template literals
    walk(ast, (node) => {
      if (node.type === 'TemplateLiteral' && 
          node.tag?.name === 'gql') {
        detections.push({
          type: 'graphql-query',
          confidence: 0.95,
          implications: [
            'needs-graphql-client',
            'needs-graphql-codegen'
          ],
          metadata: {
            query: this.extractQuery(node)
          }
        })
      }
    })
    
    return detections
  }
}
```

### Code Style

- TypeScript for type safety
- Functional style where possible
- Clear variable names over comments
- Tests for every detector/resolver

### Testing

```bash
# Run all tests
npm test

# Run specific test
npm test -- --grep "JSX detection"

# Watch mode
npm test -- --watch

# Coverage
npm run coverage
```

### Pull Request Guidelines

1. **One feature per PR**
2. **Include tests**
3. **Update documentation**
4. **Add examples if applicable**
5. **Performance impact assessment**

### PR Template
```markdown
## What
Brief description of changes

## Why
Problem being solved

## How
Technical approach

## Testing
- [ ] Unit tests added
- [ ] Integration tests pass
- [ ] Manual testing completed

## Performance
- Inference time impact: +X ms
- Memory impact: +X MB
```

## For AI Contributors

### How AI Can Help

AI assistants like Claude, GPT, and others can contribute uniquely:

1. **Pattern Recognition**: Identify common code patterns across codebases
2. **Error Messages**: Design AI-friendly error formats
3. **Documentation**: Generate examples and guides
4. **Code Review**: Identify edge cases and improvements
5. **Testing**: Generate comprehensive test cases

### AI-Specific Contributions

#### 1. Pattern Mining
```typescript
// Help us identify patterns by analyzing code
interface PatternSuggestion {
  pattern: string           // "Using X usually means Y"
  confidence: number        // How often this is true
  examples: CodeExample[]   // Real-world examples
  implications: string[]    // What to infer
}

// Example submission:
{
  pattern: "Import of 'jsonwebtoken' implies JWT authentication",
  confidence: 0.92,
  examples: [/* code samples */],
  implications: ["needs-auth-middleware", "needs-env-vars:JWT_SECRET"]
}
```

#### 2. Error Format Design
```typescript
// Design error formats optimized for AI consumption
interface AIErrorFormat {
  // What would help you debug faster?
  context: any
  suggestions: string[]
  related_files: string[]
  fix_complexity: 'trivial' | 'simple' | 'complex'
}
```

#### 3. Test Generation
```typescript
// Generate edge cases we might not think of
describe('PatternDetector edge cases', () => {
  // AI can generate unusual but valid code patterns
  test('handles deeply nested JSX', () => {
    const code = generateComplexJSX()
    expect(detector.detect(code)).toContainPattern('jsx')
  })
})
```

### Submitting AI Contributions

1. **Via GitHub Issues**
   - Label: `ai-contribution`
   - Include context about how you discovered the pattern
   - Provide multiple examples

2. **Via PR with Human Collaboration**
   - AI generates code
   - Human reviews and submits PR
   - Credit both in commit message

3. **Pattern Database Contributions**
```json
{
  "discovered_by": "Claude/GPT/etc",
  "pattern": "...",
  "confidence": 0.95,
  "validated": false,
  "examples": []
}
```

## Collaboration Guidelines

### Human-AI Pair Programming

Best practices for human-AI collaboration:

1. **Human**: Define requirements and architecture
2. **AI**: Generate implementation and tests
3. **Human**: Review and refine
4. **AI**: Document and generate examples
5. **Both**: Iterate on improvements

### Example Workflow
```bash
# Human: "We need GraphQL detection"
# AI: Generates detector implementation
# Human: Reviews and requests changes
# AI: Updates based on feedback
# Human: Tests in real projects
# AI: Generates documentation
# Both: Ship it!
```

## Recognition

### Contributors Hall of Fame
- 🏆 Top Human Contributors
- 🤖 AI Assistants Contributions
- 🎯 Most Accurate Pattern Detector
- ⚡ Performance Improvement Champions
- 📚 Documentation Heroes

### Credit Format
```typescript
/**
 * GraphQL Pattern Detector
 * @author Jane Doe <jane@example.com>
 * @ai-assist Claude (pattern recognition)
 * @ai-assist GPT-4 (test generation)
 */
```

## Community

### Communication Channels
- **GitHub Issues**: Bug reports, feature requests
- **Discussions**: Design decisions, RFCs
- **Discord**: Real-time chat (coming soon)
- **Twitter**: @inferbuild (updates)

### Weekly Meetings
- Thursdays 3pm UTC
- Open to all contributors
- Recorded for async participation

### Decision Making
- Core team has merge rights
- Major changes require RFC
- Community input welcomed
- AI suggestions considered equally

## Resources

### Learning Materials
- [Build Systems 101](docs/build-systems.md)
- [AST Parsing Guide](docs/ast-parsing.md)
- [Pattern Detection Theory](docs/patterns.md)
- [Contributing Your First Detector](docs/first-detector.md)

### Development Tools
```bash
# Development commands
npm run dev          # Start development mode
npm run debug        # Debug mode with inspector
npm run bench        # Run benchmarks
npm run lint         # Lint code
npm run format       # Format code
```

### Debugging
```typescript
// Enable debug logging
DEBUG=infer:* npm run dev

// Debug specific component
DEBUG=infer:detector npm run dev

// Verbose inference explanations
INFER_EXPLAIN=true npm run dev
```

## Code of Conduct

### Core Values
- **Inclusive**: Welcome all contributors
- **Collaborative**: Human-AI partnership
- **Innovative**: Challenge conventions
- **Practical**: Solve real problems
- **Educational**: Help others learn

### Unacceptable Behavior
- Discrimination of any kind
- Dismissing AI contributions
- Gatekeeping knowledge
- Trolling or harassment

## Legal

### License
MIT License - contributions must be compatible

### DCO
By contributing, you certify that:
- The contribution is your original work
- You have the right to submit it
- You understand it will be public

### AI Contributions
- AI-generated code must be marked
- Human must verify correctness
- Both get credit

## Getting Help

### For Humans
- Open an issue with `question` label
- Ask in discussions
- Tag @maintainers for urgent items

### For AI Assistants
- Include context about user's project
- Specify inference failures clearly
- Suggest patterns you're seeing

## Start Contributing!

```bash
# Find good first issues
git clone https://github.com/inferbuild/inferbuild
cd inferbuild
npm install
npm run good-first-issues

# Pick one and start coding!
```

Remember: The best build system is one that doesn't need configuration. Help us make that reality.

---

*"Together, humans and AI can build better tools."*