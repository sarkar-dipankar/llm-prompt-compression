# GIST Tokens: Learned Compression through Attention Masking

[Paper (arXiv:2401.09390)](../papers/gist-tokens.pdf)

## Algorithm Overview

GIST Tokens represent a sophisticated approach to prompt compression that modifies Transformer attention masks during training to create compressed representations. This method introduces a novel architecture where gist tokens attend to full prompts while generation tokens access only compressed versions.

## How It Works

### Core Approach
GIST Tokens work through:
- **Attention Mask Modification**: Alters Transformer attention patterns during training
- **Dual-Token System**: Uses gist tokens and generation tokens with different access patterns
- **Training-Time Integration**: Requires modifications to the model architecture during training

### Key Features
1. **Architecture Integration**: Works within the Transformer architecture through attention modifications
2. **Efficient Representation**: Creates compressed representations that preserve essential information
3. **Caching Benefits**: Enables efficient caching mechanisms for repeated prompts
4. **FLOPs Reduction**: Achieves significant computational efficiency improvements

### Technical Details
- Modifies attention masks in Transformer layers during training
- Gist tokens have access to the full prompt
- Generation tokens access only the compressed gist representations
- Enables up to 26x compression ratios with minimal quality loss

## Comparison with Other Methods

### vs. Token-Level Methods (LLMLingua, LLMLingua-2)
| Aspect | Token-Level Methods | GIST Tokens |
|--------|---------------------|-------------|
| **Approach** | Selective token removal | Attention mask modification |
| **Training Requirement** | None (post-processing) | Required during training |
| **Model Modification** | None | Architecture changes needed |
| **Compression Ratio** | Up to 20x | Up to 26x |
| **FLOPs Reduction** | Moderate | Up to 40% |

### vs. Semantic Approaches (CPC, SCOPE)
GIST Tokens differ from semantic approaches in:
- **Processing Level**: Operates at the attention mechanism level rather than sentence/chunk level
- **Training Requirement**: Requires model training vs. post-processing approaches
- **Compression Mechanism**: Uses learned attention patterns rather than explicit semantic analysis

### vs. Extreme Compression (500xCompressor)
While both are learned compression methods:
- **GIST Tokens**: Focus on attention-based compression with moderate ratios (26x)
- **500xCompressor**: Uses KV values for extreme compression (up to 480x)
- **Trade-off**: GIST Tokens offer better quality retention at lower compression ratios

### vs. Attention-Based Methods (EHPC, H2O)
GIST Tokens are related to attention-based methods but with key differences:
- **EHPC**: Uses specific attention heads for token selection (training-free)
- **H2O/SnapKV**: Focuses on KV cache compression
- **GIST Tokens**: Modifies attention patterns during training for compression

## Performance Characteristics

GIST Tokens demonstrate several key performance advantages:

1. **Compression Ratios**: Achieves up to 26x compression
2. **FLOPs Reduction**: Up to 40% reduction in computational requirements
3. **Quality Preservation**: Minimal quality loss in human evaluations
4. **Caching Efficiency**: Enables more effective caching mechanisms

The method achieves superior compression-quality trade-offs compared to post-processing methods, with the benefit of being integrated into the model architecture.

## Use Cases

1. **Repeated Prompt Scenarios**: Where caching and reuse of compressed prompts is beneficial
2. **Resource-Constrained Environments**: Where FLOPs reduction is important
3. **High-Frequency Applications**: Where computational efficiency is crucial
4. **Custom Model Deployments**: Where model architecture modifications are possible
5. **Research Applications**: Where maximum compression efficiency is required

## Limitations

1. **Training Requirements**: Requires model modifications and training, unlike post-processing methods
2. **API Incompatibility**: Cannot work with black-box commercial LLMs accessed via APIs
3. **Architecture Specificity**: Tied to Transformer-based architectures
4. **Implementation Complexity**: More complex to implement than post-processing approaches

## Advantages

1. **Integrated Solution**: Compression is built into the model architecture
2. **Superior Trade-offs**: Better compression-quality balance than post-processing methods
3. **Caching Benefits**: Enables efficient prompt caching and reuse
4. **Computational Efficiency**: Significant FLOPs reduction benefits
5. **Scalability**: Works well with large-scale deployments where repeated prompts are common