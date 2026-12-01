# SoLMo-100M-Base (Pre-Release)

**SoLMo-100M-Base** is the newest model from the FWKV family: a bilingual English and Romanian base model with roughly 100M parameters. It contains **no self-attention at all**. Instead, every block is built around a causal diagonal recurrent state-space model (SSM).

This is a **pre-release**. The model is under-trained and the final weights will come once training is complete. It has had no instruction tuning, RLHF, or alignment work, so right now it does one thing: continue text.

---

## Architecture at a Glance

| Component | Specification |
| :--- | :--- |
| **Type** | Causal diagonal recurrent SSM + SwiGLU FFN |
| **Total Parameters** | ~100 Million (99.6M) |
| **Hidden Dimension (`d_model`)** | 512 |
| **Layers** | 29 |
| **FFN Width** | 1,536 (SwiGLU) |
| **Context Length** | 1024 tokens |
| **Normalization** | RMSNorm (pre-norm) |
| **Weight Tying** | Tied input and output embeddings |
| **Tokenizer** | `IvmeLabs/Ivme-Conversate-v3.1-Base`, extended with SoLMo special tokens |

---

## Core Technical Innovations

### 1. The Diagonal Recurrent Core
Instead of pairwise attention, each channel carries a single scalar state updated at every step:

$$ s_t = a \cdot s_{t-1} + (1 - a) \cdot \text{SiLU}(u_t) $$

- \( a \) is a **learned, per-channel timescale**, so some channels track short-range patterns while others hold information for much longer.
- Because the state has fixed size, the model needs **no KV cache**. Memory per generated token stays constant no matter how much context has come before.

### 2. Two Views of One Recurrence
Training and generation use different formulations of the same computation:
- **Training:** an exact FFT-convolution form processes whole sequences in parallel.
- **Generation:** an explicit step-by-step recurrent path runs with constant memory per token.

Both compute the same function, so the model behaves identically whichever path runs.

### 3. Tied Embeddings
Input and output embeddings share one matrix, which keeps the parameter budget focused on the blocks that do the work at this scale.

### 4. Bilingual Pretraining Mixture
English and Romanian each receive about 2.25B tokens, with code as a separate 10% supplement. Romanian is not a translated afterthought: it gets the same token budget as English.

---

## Training Regimen

SoLMo is a pretrain-only model, and the training pipeline is set up to stream data directly from Hugging Face Datasets with no local corpus copy.

### Data Mixture
- **English general:** FineWeb (1.30B tokens)
- **English education:** FineWeb-Edu, score ≥ 3 (0.55B tokens)
- **English math:** FineMath, 4+ subset (0.40B tokens)
- **Romanian general:** FineWeb-2, `ron_Latn` (2.25B tokens)
- **Code:** StackV2 Edu, permissive licenses only (0.50B tokens)

**Total Target:** 5B input tokens

### Optimization
- **Objective:** Next-token prediction, sequence length 1,024
- **Optimizer:** AdamW (β = 0.9, 0.95), weight decay 0.10
- **Learning Rate:** \( 3 \times 10^{-4} \) peak, linear warmup over 50M tokens, cosine decay to 10% of peak
- **Batch:** About 16K tokens per optimizer step (1 sequence × 16 accumulation steps)
- **Precision:** Mixed FP16 with a gradient scaler, FFT computed in FP32
- **Gradient Clipping:** 1.0

> [!Note]
> Checkpoints are saved every 1,000 steps, including data-stream state, so training resumes exactly where it stopped.

---

## Performance & Speed

Because the recurrence is diagonal and fixed-size, memory does not grow with context length the way it does for attention models. Generation runs step by step with a constant footprint per token.

- **Inference Style:** True recurrence. No KV cache.
- **Hardware Target (training):** A single NVIDIA T4 (Volta or newer)
- **Throughput:** Not yet benchmarked in this pre-release.

---

## Usage Example

SoLMo uses a custom architecture, so it requires `trust_remote_code=True`. Standard `AutoModelForCausalLM` loading will not work.

```py
from transformers import pipeline, AutoTokenizer

tok = AutoTokenizer.from_pretrained("FWKV/SoLMo-100M-PR", trust_remote_code=True)
pipe = pipeline(
    "text-generation",
    model="FWKV/SoLMo-100M-PR",
    tokenizer=tok,
    trust_remote_code=True,
    do_sample=True,
    temperature=0.3,
)

print(pipe("France is one of the most beautiful cities in"))
```

For Romanian, try a prompt such as "Când eram mic, bunicii mei locuiau într-un sat liniștit de lângă".

---

## Strengths & Limitations

| Strengths | Limitations |
| :--- | :--- |
| **Constant-Memory Inference:** No KV cache, state size fixed per channel. | **Under-Trained:** Pre-release weights, final checkpoint still pending. |
| **Bilingual by Design:** Equal token budget for English and Romanian. | **Factual Hallucination:** As a 100M model, fact retrieval is limited. |
| **Pure Recurrence:** No self-attention, no positional embeddings. | **No Alignment:** No instruction tuning, RLHF, or safety training. |
| **Research-Friendly:** Clean base for studying non-attention architectures. | **Untested Beyond 1,024 Tokens:** Long-range behavior is unverified. |

---

## Licensing & Acknowledgements

**License:** Apache 2.0 (model weights). Dataset licenses carry their own terms. Common Crawl terms and upstream record rights still apply, and code license metadata can be inaccurate, so review these before redistribution or commercial use.

Built by the **FWKV Project** and **FlameF0X** on the Hugging Face ecosystem.
