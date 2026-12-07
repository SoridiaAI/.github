# Soridia

**Intelligence, built lean.**

Soridia is a small, independent AI lab. Our goal is frontier-level AI without frontier-level compute.

## Eluce 1

Our first model: a 184.6M-parameter language model, built from scratch.

- Our own 32k tokenizer
- 3.68B tokens of human-written text
- One H100 GPU, about 3.4 hours, roughly $16 of compute

Zero-shot, against GPT-2 small (124M):

| Benchmark | Eluce 1 | GPT-2 small |
|---|---|---|
| HellaSwag | 32.2 | 31.1 |
| ARC-Easy | 52.1 | 43.8 |
| ARC-Challenge | 25.3 | 22.7 |
| PIQA | 62.8 | 62.9 |
| WinoGrande | 51.1 | 51.6 |
| LAMBADA | 28.0 | 32.6 |

We never train on the benchmarks we report, and we share the results we lose.

## Follow along

[Launch thread](https://x.com/SoridiaAI/status/2129906970010239002) · [@SoridiaAI on X](https://x.com/SoridiaAI)
