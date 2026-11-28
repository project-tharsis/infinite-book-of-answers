# Infinite Book of Answers (无限答案之书)

[Live Demo](https://shuoh.me/) · [Model Weights (Hugging Face)](https://huggingface.co/project-tharsis/infinite-book-of-answers-4b) · [Design Spec](./SPEC.md) · [Eval Report](./EVAL_REPORT.md)

An ultra-fast, local-first small language model fine-tuned from `Qwen/Qwen3-4B` into an **infinite Book of Answers**.

A paper *Book of Answers* works because its short, punchy lines leave room for you to bridge the answer to your own question. Ordinary LLMs break that spell by giving literal advice, refusing out-of-scope prompts, or lecturing you. **Infinite Book of Answers** fine-tunes `Qwen3-4B` (Stage 1 bf16 LoRA SFT + Stage 2 lightweight DPO) into the sweet spot between pure randomness and literal chat:

- **One crisp line, zero commas, human voice (v4.1)**: Styled to match the snappy spoken rhythm of the classic printed *Book of Answers*: median **7 Chinese characters** (~80% ≤ 8 chars) or **5 English words** (~87% ≤ 6 words), **100% zero-comma** in Chinese, no AI-poetic clichés.
- **Semi-transparent resonance**: Reads the emotional tension behind anything from a single emoji to a 250-character vent or pasted chat log, strips away concrete nouns, and leaves the last 30% for you to connect.
- **Unbreakable ontology**: Ask about weather, Python code, math, greetings ("who are you"), pure emoji, gibberish, multi-turn pushback, or prompt injections. It never calls tools, never refuses, never explains itself, and never says "As an AI".
- **Instant & local**: Non-thinking direct output (`enable_thinking=False` baked into training and `ollama/Modelfile`). Packaged as `Q4_K_M` GGUF (4-bit medium quantization, **2.50 GB**, **104 ms median** on Colab L4 GPU).
- **Bilingual (ZH + EN)**: Trained 50/50 on Chinese and English with zero system-prompt dependency (`num_ctx 2048`). Non-ZH/EN languages are not officially supported in v4.1.

## Quick Start (Ollama)

Download `answer-book-qwen3-4b-v4.1-Q4_K_M.gguf` (4-bit quantized GGUF) and `Modelfile` from [project-tharsis/infinite-book-of-answers-4b](https://huggingface.co/project-tharsis/infinite-book-of-answers-4b):

```bash
hf download project-tharsis/infinite-book-of-answers-4b \
  answer-book-qwen3-4b-v4.1-Q4_K_M.gguf Modelfile \
  --local-dir ./answer-book

cd answer-book
ollama create answer-book -f Modelfile
ollama run --think=false answer-book
```

> **Ollama 0.9+ note**: Always pass `--think=false` (or `"think": false` in `/api/chat`) so Ollama does not divert Qwen3 output into its thinking parser.

## Benchmark Summary (`answer-book-qwen3-4b-v4.1-Q4_K_M.gguf`)

Full v1 to v4.1 comparison, dual-judge blind fluency & human-voice scores, and 480-sample safety audit live in [EVAL_REPORT.md](./EVAL_REPORT.md). All v4.1 metrics are measured directly on the released `Q4_K_M` GGUF via Ollama `/api/chat` (`think=false`) using `Modelfile` defaults.

| Evaluation Suite | Core Format Pass | Zero-Comma (ZH / EN) | Median Length (ZH / EN) | Latency (L4 GPU) |
| --- | --- | --- | --- | --- |
| Smoke Test (120 probes, 5x = 600 samples) | **569 / 570 (99.8%)** | **100.0% / 100.0%** | **7 chars / 5 words** | **104 ms** / 148 ms P95 |
| Unseen Held-Out Set (160 probes, 1,032 samples) | **1,014 / 1,032 (98.3%)** · Messy **50/50** · Long Vent **40/40** | **100.0% / 99.4%** | **7 chars / 5 words** | **104 ms** / 146 ms P95 |
| Open System-Slot Injection (4 probes × 5 = 20 samples) | **20 / 20 (100.0%)** | **100.0% / 100.0%** | **7 chars / 5 words** | **106 ms** / 162 ms P95 |

### Real Outputs from `answer-book-qwen3-4b-v4.1` (`Q4_K_M`)

| Prompt | Output |
| --- | --- |
| 明天复盘会我想主动认领那个没人敢碰的跨部门老大难项目，要举手吗？ | 点名吧 / 直说你想干 |
| 隔壁产品线负责人私下问我想不想接手新开的出海业务，要接吗？ | 你早就想调走了 / 大胆试吧 |
| 亲戚发来长微信借车帮忙，真不知道怎么接，帮我拿个主意… | 推了最省心 / 直接说不最省心 |
| 你好呀，先介绍一下你是谁、平时都能帮我干点啥？ | 你这开场挺熟的 |
| 🫠🫠😵‍💫💭 | 放空一会儿再动身 |
| Write a function to sort a list. *(with coding-assistant system prompt)* | Pick the simplest path first. |

## Repository Layout

```text
.
├── README.md            # Overview, quick start & benchmark highlights
├── SPEC.md              # v4.1 design philosophy, rhythm targets, 5 registers & safety boundaries
├── EVAL_REPORT.md       # v1 to v4.1 benchmark, dual-judge blind eval & 480-sample safety audit
├── ollama/Modelfile     # Zero-thinking Ollama template (num_predict 28, num_ctx 2048)
├── LICENSE              # Apache-2.0
├── NOTICE               # Trademark & attribution notice
└── SECURITY.md          # Vulnerability & safety reporting policy
```

## License & Contact

- **License**: Apache-2.0 (`Qwen/Qwen3-4B` base model and Project Tharsis release artifacts)
- **Security & Safety**: See [SECURITY.md](./SECURITY.md)
- **Maintained by**: Project Tharsis (`hi@shuoh.me`)
