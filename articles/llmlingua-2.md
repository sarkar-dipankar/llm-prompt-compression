# LLMLingua-2: Task-Agnostic Prompt Compression

[Paper (arXiv:2403.11802)](../papers/llmlingua-2.pdf)

## Algorithm Overview

LLMLingua-2 is a task-agnostic prompt compression method designed to efficiently compress prompts for large language models (LLMs) while maintaining performance. It's part of the LLMLingua series, which aims to accelerate LLM inference and enhance the perception of key information through prompt and KV-cache compression.

## How It Works

### Core Approach
LLMLingua-2 uses **data distillation** to train a compact compression model:
- Trained using token classification data distilled from GPT-4
- Employs a BERT-level encoder architecture for efficiency
- Designed to identify and remove non-essential tokens from prompts

### Key Features
1. **Task-Agnostic**: Works across various NLP tasks without task-specific tuning
2. **Out-of-Domain Robustness**: Better generalization to unseen domains compared to its predecessor
3. **Efficiency**: 3x-6x faster performance than original LLMLingua
4. **Compression Ratio**: Achieves up to 20x compression with minimal performance loss

### Technical Details
- Uses a small, well-trained language model for token importance scoring
- Removes tokens identified as non-essential while preserving key information
- Maintains original prompt semantics and structure through selective compression
- Bidirectional context enables better token importance scoring

## Comparison with Other Methods

### vs. Original LLMLingua
| Aspect | LLMLingua | LLMLingua-2 |
|--------|-----------|-------------|
| **Training** | Direct training on token importance | Data distillation from GPT-4 |
| **Architecture** | GPT2-small/LLaMA-7B based | BERT-level encoder |
| **Performance** | Baseline | 3x-6x faster |
| **Robustness** | Good | Better out-of-domain generalization |
| **Task Handling** | Task-specific optimization | Task-agnostic approach |

### vs. Rule-Based Compression (Selective Context)
Unlike parameter-free alternatives that use self-information metrics with syntactic parsing, LLMLingua-2 uses learned compression through data distillation, providing:
- Better performance across diverse domains
- More sophisticated token importance scoring
- Improved handling of complex linguistic structures

### vs. Semantic Approaches (CPC, SCOPE)
LLMLingua-2 operates at the token level while semantic approaches work at sentence/chunk levels:
- **LLMLingua-2**: Better compression ratios but may produce fragmented outputs
- **Semantic approaches**: Prioritize readability and meaning preservation over maximum compression

### vs. Learned Compression (GIST, 500xCompressor)
LLMLingua-2 offers a middle ground between simplicity and effectiveness:
- Simpler than GIST Tokens which require model architecture modifications
- Less extreme than 500xCompressor which achieves 480x compression ratios
- More robust than both in out-of-domain scenarios

## Performance Characteristics

LLMLingua-2 demonstrates superior performance in several key areas:

1. **Speed**: 3x-6x faster than original LLMLingua
2. **Generalization**: Better out-of-domain performance
3. **Task Agnosticism**: Works across various NLP tasks without retraining
4. **Compression Quality**: Maintains 90%+ performance at moderate compression levels

The method was evaluated across diverse datasets and showed consistent performance improvements over the original LLMLingua while maintaining compression effectiveness.

## Use Cases

1. **Long Document Processing**: Compress lengthy documents while preserving key information
2. **RAG Systems**: Reduce retrieval context size while maintaining quality
3. **Chat Applications**: Speed up response times by compressing conversation history
4. **Code Processing**: Compress lengthy code prompts for faster processing
5. **Meeting Summarization**: Process long meeting transcripts efficiently

## Limitations

1. **Data Distillation Dependency**: Requires access to high-quality teacher models (like GPT-4) for training
2. **Encoder Architecture**: Still requires model-specific encoders for optimal performance
3. **Compression Limits**: While better than original LLMLingua, still faces challenges at extreme compression ratios (>20x)
4. **Semantic Coherence**: Token-level compression may still produce fragmented outputs in some cases

## Advantages

1. **Cost Efficiency**: Reduces both prompt and generation lengths, lowering API costs
2. **Extended Context Support**: Mitigates "lost in the middle" issues in long prompts
3. **No Additional Training**: Works with existing LLMs without retraining
4. **Knowledge Retention**: Preserves important information like in-context learning (ICL) examples
5. **KV-Cache Benefits**: Indirectly compresses KV-cache for faster inference