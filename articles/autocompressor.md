# AutoCompressor: Recursive Prompt Compression for Ultra-Long Contexts

*Note: While this technique is mentioned in our survey, we were unable to locate the specific paper that introduced this method. If you know of the original paper, please contribute by submitting a pull request or opening an issue.*

## Algorithm Overview

AutoCompressor is a learned compression technique designed to handle ultra-long contexts through recursive compression. It processes segments up to 30,720 tokens by iteratively compressing sub-prompts and using summary vectors as soft prompts, making it particularly effective for long-form applications.

## How It Works

### Core Approach
AutoCompressor operates through:
- **Recursive Processing**: Handles ultra-long contexts by breaking them into manageable segments
- **Iterative Compression**: Compresses sub-prompts through multiple iterations
- **Soft Prompt Generation**: Uses summary vectors as soft prompts for downstream tasks
- **Unsupervised Learning**: Works without requiring labeled training data

### Key Features
1. **Ultra-Long Context Handling**: Processes segments up to 30,720 tokens
2. **Recursive Architecture**: Breaks down complex prompts into smaller components
3. **Summary Vector Representation**: Creates compact representations for efficient processing
4. **Unsupervised Approach**: No requirement for labeled training examples

### Technical Details
- Processes long prompts through recursive segmentation
- Employs iterative compression algorithms on sub-prompts
- Generates summary vectors that serve as soft prompts
- Maintains performance on in-context learning tasks while reducing inference costs

## Comparison with Other Methods

### vs. Token-Level Methods (LLMLingua, LLMLingua-2)
| Aspect | Token-Level Methods | AutoCompressor |
|--------|---------------------|----------------|
| **Context Length** | Limited to moderate lengths | Handles ultra-long contexts (30,720 tokens) |
| **Processing Approach** | Direct token removal | Recursive segmentation and compression |
| **Supervision** | Some require training | Unsupervised |
| **Representation** | Hard token removal | Soft prompt generation |

### vs. Semantic Approaches (CPC, SCOPE)
While semantic approaches focus on meaning preservation:
- **Semantic Methods**: Work at sentence/chunk level with fixed processing
- **AutoCompressor**: Uses recursive processing for scaling to ultra-long contexts
- **Representation**: Semantic methods generate text, AutoCompressor creates vector representations

### vs. Other Learned Compression (GIST, 500xCompressor)
AutoCompressor differs from other learned methods:
- **GIST Tokens**: Modifies attention patterns during training
- **500xCompressor**: Uses KV values for extreme compression
- **AutoCompressor**: Focuses on recursive processing for ultra-long contexts

### vs. Attention-Based Methods (EHPC, H2O)
Attention-based methods focus on KV cache compression, while AutoCompressor focuses on prompt compression through recursive processing.

## Performance Characteristics

AutoCompressor demonstrates unique performance characteristics:

1. **Scalability**: Handles ultra-long contexts up to 30,720 tokens
2. **Recursive Efficiency**: Processes long prompts through divide-and-conquer approach
3. **Task Performance**: Maintains performance on in-context learning tasks
4. **Inference Cost Reduction**: Dramatically reduces costs for long-form applications

## Use Cases

1. **Long-Document Processing**: Handling extensive documents that exceed typical context windows
2. **Book-Length Content**: Processing entire books or lengthy manuscripts
3. **Research Paper Analysis**: Working with comprehensive academic documents
4. **Legal Document Review**: Processing extensive legal briefs and case files
5. **Codebase Analysis**: Working with large software codebases

## Limitations

1. **Complexity**: More complex architecture than simpler token removal methods
2. **Computational Requirements**: Recursive processing may require significant computational resources
3. **Implementation Challenge**: More difficult to implement than post-processing approaches
4. **API Incompatibility**: Cannot work with black-box commercial LLMs accessed via APIs

## Advantages

1. **Ultra-Long Context Support**: Uniquely capable of handling very long prompts
2. **Unsupervised Learning**: No requirement for labeled training data
3. **Recursive Scalability**: Scales to arbitrary prompt lengths through recursive processing
4. **Performance Maintenance**: Preserves task performance while reducing inference costs
5. **Soft Prompt Flexibility**: Summary vectors as soft prompts offer flexible downstream usage