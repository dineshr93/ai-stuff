# Model Jargons — Quick Reference Guide

A glossary of common terms, suffixes, and abbreviations you'll encounter in the LLM ecosystem.

---

## File Formats & Quantization

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **GGUF** | GPT-Generated Unified Format | Standard format for llama.cpp, Ollama, LM Studio, etc. Contains weights, tokenizer & metadata. |
| **GPTQ** | GPT Post-Training Quantization | Quantization method mainly for CUDA GPUs. |
| **AWQ** | Activation-Aware Weight Quantization | Preserves important weights based on activation data. |
| **EXL2** | ExLlama v2 Quantization | Flexible per-layer quant for very fast ExLlama inference. |
| **imatrix** | Importance Matrix | Calibration data used during quantization to improve quality. |

## Quantization Levels

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **Q4_K_M** | 4-bit K-quant (Medium) | Most popular balanced quantization for daily use. |
| **Q5_K_M / Q5_K_S** | 5-bit K-quant (Medium / Small) | Higher quality than Q4. Recommended when you have enough RAM. |
| **Q3_K_M / Q3_K_L** | 3-bit K-quant | Aggressive compression for very large models. |
| **IQ4_XS / IQ3_M / IQ2_XXS** | Importance-aware Quant (I-quant) | Smarter quantization using importance matrix. Often best quality at low bits. |
| **Q8_0 / Q6_K** | 8-bit / 6-bit quantization | Near-lossless. Excellent quality, higher memory usage. |
| **UD** | Unsloth Dynamic (Dynamic 2.0) | Unsloth's advanced per-layer dynamic quantization. Better quality than standard K-quants at same size. |

## Precision Formats

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **FP16 / BF16 / FP8** | 16-bit Float / Brain Float / 8-bit Float | High precision formats. FP16 is the baseline for full quality. |

## Architecture

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **MoE** | Mixture of Experts | Only subset of parameters activate. Allows huge total size with lower active memory (e.g. 106B total, 12B active). |
| **MTP** | Multi-Token Prediction | Model predicts multiple tokens at once. Improves generation speed. |
| **8x22B / 4x32B** | MoE Expert Notation | Shows number of experts and their size (only some activate). |
| **RoPE / YaRN / NTK** | Rotary Position Embeddings + extensions | Methods for extending context length. |

## Model Variants (Suffixes)

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **Air** | Lightweight / Efficient variant | Smaller & faster MoE version (e.g., GLM-4.5-Air). Good balance of performance and speed. |
| **-V / -VL** | Vision / Vision-Language | Multimodal model that can understand images, OCR, diagrams. |
| **-128K / -1M / -32K** | Context Window Size | Maximum number of tokens the model can handle in one prompt. |
| **-32B / -72B / -106B** | Parameter Count | Size of the model. For MoE models this is usually total parameters. |
| **-Preview / -Beta** | Preview / Early Release | Not final version — may contain bugs or lower performance. |
| **-Turbo / -Pro / -Max** | Performance Tier | Marketing labels: Turbo = faster/lighter, Pro/Max = more capable. |
| **R1 / Thinking** | Reasoning-optimized ("o1-like") | Trained for deep chain-of-thought reasoning. |

## Training & Fine-Tuning

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **Instruct / IT / Chat** | Instruction-Tuned | Fine-tuned to follow instructions and chat naturally. |
| **Base** | Pre-trained base model | Raw model before instruction tuning. Better for further fine-tuning. |
| **-Coder / -Math / -Reasoning** | Specialized fine-tune | Optimized for coding, mathematics, or complex reasoning. |
| **SFT** | Supervised Fine-Tuning | Initial instruction tuning stage. |
| **LoRA / QLoRA** | Low-Rank Adaptation / Quantized LoRA | Efficient fine-tuning method. Common for creating specialized models. |
| **Merge / Mergekit** | Model Merge | Combining multiple fine-tunes to create a stronger overall model. |

## Alignment Methods

| Term | Full Form | Explanation |
|------|-----------|-------------|
| **RLHF** | Reinforcement Learning from Human Feedback | Classic human preference alignment technique. |
| **-DPO / -ORPO / -KTO** | Direct Preference Optimization (and variants) | Alignment methods used to improve helpfulness and behavior. |
| **-Abliterated / Uncensored** | Censorship removed | Safety alignments removed for maximum freedom (use responsibly). |
