# Selective Context: Parameter-Free Token Compression

[Paper (arXiv:2502.14048)](../papers/selective-context.pdf)

## Algorithm Overview

Selective Context is a parameter-free prompt compression method that offers an alternative approach to token-level compression. It quantifies token informativeness using self-information metrics and combines this with syntactic parsing to filter tokens while preserving grammatical coherence.

## How It Works

### Core Approach
Selective Context operates through:
- **Self-Information Metrics**: Uses I(xi) = -log P(xi|x<i) to quantify token informativeness
- **Syntactic Parsing**: Incorporates SpaCy syntactic parsing to preserve grammatical structure
- **Parameter-Free Design**: No model training required, making it lightweight and accessible

### Key Features
1. **No Training Required**: Completely parameter-free approach
2. **Information-Theoretic Foundation**: Based on self-information metrics
3. **Syntactic Preservation**: Uses SpaCy parsing to maintain grammatical coherence
4. **Simplicity**: Straightforward implementation without complex architectures

### Technical Details
- Calculates self-information for each token based on conditional probabilities
- Uses SpaCy for syntactic analysis and parsing
- Filters tokens based on information content while preserving grammatical structure
- Currently limited to noun phrase boundaries for syntactic preservation

## Comparison with Other Methods

### vs. LLMLingua Series
| Aspect | LLMLingua | Selective Context |
|--------|-----------|-------------------|
| **Training** | Uses small LMs for scoring | Parameter-free |
| **Complexity** | Complex two-stage process | Simple information-based filtering |
| **Syntactic Preservation** | Limited | Uses SpaCy parsing |
| **Implementation** | Requires model integration | Standalone implementation |

### vs. Semantic Approaches (CPC, SCOPE)
While both aim to preserve meaning:
- **Selective Context**: Operates at token level with syntactic constraints
- **Semantic Methods**: Work at sentence/chunk level with semantic focus
- **Trade-off**: Selective Context is simpler but more limited in syntactic coverage

### vs. Learned Compression (GIST, 500xCompressor)
Selective Context differs significantly from learned methods:
- **Learned Methods**: Require training and architecture modifications
- **Selective Context**: Completely parameter-free
- **Performance**: Generally lower compression ratios but easier deployment

### vs. Attention-Based Methods (EHPC, H2O)
Attention-based methods focus on identifying important tokens through attention mechanisms, while Selective Context uses information-theoretic measures and syntactic parsing.

## Performance Characteristics

Selective Context offers a unique performance profile:

1. **Simplicity**: No training or model integration required
2. **Grammatical Coherence**: Better preservation of syntactic structure than pure token removal
3. **Limited Scope**: Currently restricted to noun phrase boundaries
4. **Accessibility**: Easy to implement and deploy without specialized knowledge

## Use Cases

1. **Rapid Prototyping**: When quick implementation is needed without model training
2. **Resource-Constrained Environments**: Where model training is not feasible
3. **Educational Purposes**: To understand fundamental compression principles
4. **Lightweight Applications**: Where simplicity is more important than maximum compression

## Limitations

1. **Syntactic Limitations**: Currently limited to noun phrase boundaries
2. **Lower Compression Ratios**: Generally achieves lower compression than trained methods
3. **No Domain Adaptation**: Cannot be specialized for specific domains or tasks
4. **Static Approach**: No learning from performance feedback

## Advantages

1. **Simplicity**: Completely parameter-free with straightforward implementation
2. **No Training Required**: Ready to use without any model training
3. **Syntactic Awareness**: Preserves grammatical coherence through parsing
4. **Accessibility**: Low barrier to entry for implementing prompt compression
5. **Transparency**: Clear, interpretable compression decisions based on information metrics