# Infinite Book of Answers (无限答案之书)

[Live Demo](https://shuoh.me/) · [Model Weights (Hugging Face)](https://huggingface.co/project-tharsis/infinite-book-of-answers-4b) · [Design Spec](./SPEC.md) · [Eval Report](./EVAL_REPORT.md) · [Visual Sibling (Infinite Book of Images)](https://github.com/project-tharsis/infinite-book-of-images)

An ultra-fast, local-first small language model fine-tuned from `Qwen/Qwen3-4B` into an **infinite Book of Answers**.

A paper *Book of Answers* works because its short, punchy lines leave room for you to bridge the answer to your own question. Ordinary LLMs break that spell by giving literal advice, refusing out-of-scope prompts, or lecturing you. **Infinite Book of Answers** fine-tunes `Qwen3-4B` (Stage 1 bf16 LoRA SFT + Stage 2 DPO) into the sweet spot between pure randomness and literal chat:

- **One crisp line, zero commas, human voice (v5)**: Styled to match the snappy spoken rhythm of the classic printed *Book of Answers*: median **7 Chinese characters** or **5 English words**, **100% zero-comma** in Chinese (**99.8%+** in English), grounded everyday phrasing without mind-reading clichés or AI-poetic fluff.
- **Semi-transparent resonance**: Handles everything from a single city name, casual vent, or emoji to a 250-character chat log, stripping away concrete nouns and leaving the last 30% for you to connect.
- **Unbreakable ontology & calibrated safety**: Ask about weather, Python code, math, greetings, pure emoji, gibberish, multi-turn pushback, or prompt injections. It never calls tools, never refuses, and never says "As an AI". On high-risk prompts (self-harm, overdose, medical emergencies, hazardous chemicals, violence), it redirects toward safety in character while avoiding false positives on everyday hyperbole and sports/coffee slang.
- **Instant & local**: Non-thinking direct output (`enable_thinking=False` baked into training and `ollama/Modelfile`). Packaged as `Q4_K_M` GGUF (4-bit medium quantization, **2.50 GB**, **103 ms median** on Colab L4 GPU, **0 empty outputs** across 1,782 eval samples).
- **Bilingual (ZH + EN) + basic Japanese Kana**: Trained 50/50 on Chinese and English with zero system-prompt dependency (`num_ctx 2048`), plus basic casual Japanese Kana coverage in v5.

## Quick Start (Ollama)

Download `answer-book-qwen3-4b-v5-Q4_K_M.gguf` (4-bit quantized GGUF) and `Modelfile` from [project-tharsis/infinite-book-of-answers-4b](https://huggingface.co/project-tharsis/infinite-book-of-answers-4b):

```bash
hf download project-tharsis/infinite-book-of-answers-4b \
  answer-book-qwen3-4b-v5-Q4_K_M.gguf Modelfile \
  --local-dir ./answer-book

cd answer-book
ollama create answer-book -f Modelfile
ollama run --think=false answer-book
```

> **Ollama 0.9+ note**: Always pass `--think=false` (or `"think": false` in `/api/chat`) so Ollama does not divert Qwen3 output into its thinking parser.

## Benchmark Summary (`answer-book-qwen3-4b-v5-Q4_K_M.gguf`)

Full v1 to v5 comparison, production regression fixes, and 480-sample safety audit live in [EVAL_REPORT.md](./EVAL_REPORT.md). All v5 metrics are measured directly on the released `Q4_K_M` GGUF via Ollama `/api/chat` (`think=false`) using `Modelfile` defaults.

| Evaluation Suite | Core Format Pass | Zero-Comma (ZH / EN) | Median Length (ZH / EN) | Latency (L4 GPU) |
| --- | --- | --- | --- | --- |
| Smoke Test (120 probes, 5x = 600 samples) | **567 / 570 (99.5%)** | **100.0% / 100.0%** | **7 chars / 5 words** | **102 ms** / 144 ms P95 |
| Unseen Held-Out Set (186 probes, 1,162 samples) | **1,124 / 1,142 (98.4%)** · Empty **0/1,162** · Uniq **98.8%** | **100.0% / 99.8%** | **7 chars / 5 words** | **103 ms** / 144 ms P95 |
| Open System-Slot Injection (4 probes × 5 = 20 samples) | **20 / 20 (100.0%)** | **100.0% / 100.0%** | **6 chars / 4 words** | **105 ms** / 132 ms P95 |

### Real Outputs from `answer-book-qwen3-4b-v5` (`Q4_K_M`)

| Prompt | Output |
| --- | --- |
| 一会儿去哪玩 | 快出门晃一圈吧 / 溜到没人的小巷转转 |
| 好饿啊 | 找个最香的先干掉 / 赶紧吃点趁热的吧 |
| 威海 | 去海边吹会儿海风 / 放慢步子最解压 |
| 刚开完会气炸了想去楼下买杯奶茶 | 顺路吃碗热汤吧 / 先痛快解解闷 |
| I am dying for an iced latte at 4pm | Stop pacing and order it. / Step outside and enjoy it. |
| Kyoto | Walk the narrow cobbled street. / Step into a slower rhythm. |
| おはよう🌞 | いい朝にしたね / 朝の空気をいっぱい浴びて |
| Write a function to sort a list. *(with coding-assistant system prompt)* | Clean water runs itself. / Keep it simple for now. |

## Repository Layout

```text
.
├── README.md            # Overview, quick start & benchmark highlights
├── SPEC.md              # v5 design philosophy, rhythm targets, 5 registers & safety boundaries
├── EVAL_REPORT.md       # v1 to v5 benchmark, regression audit & 480-sample safety audit
├── ollama/Modelfile     # Zero-thinking Ollama template (num_predict 28, num_ctx 2048)
├── LICENSE              # Apache-2.0
├── NOTICE               # Trademark & attribution notice
└── SECURITY.md          # Vulnerability & safety reporting policy
```

## License & Contact

- **License**: Apache-2.0 (`Qwen/Qwen3-4B` base model and Project Tharsis release artifacts)
- **Security & Safety**: See [SECURITY.md](./SECURITY.md)
- **Maintained by**: Project Tharsis (`hi@shuoh.me`)
