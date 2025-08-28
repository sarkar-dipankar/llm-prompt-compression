# LLMLingua: Coarse-to-Fine Prompt Compression

[Paper (arXiv:2310.05736)](../papers/llmlingua.pdf)

## Algorithm Overview

LLMLingua is a coarse-to-fine prompt compression method designed to accelerate LLM inference and reduce costs. It was one of the first widely-adopted prompt compression techniques that demonstrated practical value in production environments.

## How It Works

The technique employs three key components:

1. **Budget Controller**: Maintains semantic integrity under high compression ratios by dynamically allocating compression ratios across different prompt components (instructions, demonstrations, questions).

2. **Token-level Iterative Compression Algorithm**: Better models the interdependence between compressed contents through iterative token-level processing.

3. **Instruction Tuning Based Method**: Enables distribution alignment between language models to ensure the compressed prompt maintains effectiveness.

The approach uses a two-stage process:
- **Coarse-grained stage**: Eliminates entire sentences based on perplexity scores calculated using small language models (GPT-2-small or LLaMA-7B)
- **Fine-grained compression**: Uses iterative token-level algorithms that model interdependencies between tokens

## Technical Details

- **Compression Ratios**: Up to 20x compression with minimal performance loss
- **Accuracy Retention**: Maintains 98.5% accuracy at moderate compression levels
- **Model Support**: Works with various LLMs through distribution alignment techniques

## Comparison with Other Methods

### vs. Traditional Text Summarization
Unlike generic text summarization approaches, LLMLingua is specifically optimized for LLM consumption, preserving information structure that's crucial for LLM reasoning and task performance.

### vs. Rule-Based Compression
LLMLingua outperforms simple heuristic-based methods by using learned token importance scoring from small language models, providing better semantic preservation.

### vs. LLMLingua-2
LLMLingua-2 offers several improvements over the original:
- 3x-6x faster performance
- Better out-of-domain generalization
- Task-agnostic approach vs. task-specific optimization
- Uses data distillation from GPT-4 for training

### vs. Semantic Approaches (CPC, SCOPE)
LLMLingua operates at the token level while semantic approaches work at sentence/chunk levels. Token-level methods can achieve higher compression ratios but may produce grammatically fragmented outputs compared to semantic approaches that prioritize readability.

### vs. Learned Compression (GIST, 500xCompressor)
LLMLingua is less sophisticated than learned compression methods but offers advantages in:
- Simplicity of implementation
- No requirement for model training or modification
- Better interpretability of compression decisions

## Performance Characteristics

LLMLingua was evaluated on four datasets from different scenarios:
- GSM8K (mathematical reasoning)
- BBH (BIG-Bench Hard)
- ShareGPT (conversational data)
- Arxiv-March23 (academic papers)

The method showed state-of-the-art performance with significant compression capabilities while maintaining model accuracy. It's particularly effective for:
- Reducing API costs by compressing both prompt and generation lengths
- Mitigating "lost in the middle" issues in long prompts
- Preserving important information like in-context learning (ICL) examples

## Use Cases

1. **Long Document Processing**: Compress lengthy documents while preserving key information
2. **RAG Systems**: Reduce retrieval context size while maintaining quality
3. **Chat Applications**: Speed up response times by compressing conversation history
4. **Enterprise Applications**: Microsoft Teams uses this approach for meeting analysis, processing 40k+ token conversations with substantial efficiency gains

## Limitations

1. **Model-Specific Optimization**: Requires training specific encoders for each target LLM
2. **Limited Cross-Architecture Transferability**: Techniques optimized for one LLM family may fail with different architectures
3. **Domain Adaptation Challenges**: May require additional training for specialized domains
4. **Quality Degradation at High Compression**: Performance degrades beyond 20x compression ratios