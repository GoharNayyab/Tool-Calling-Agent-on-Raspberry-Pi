# Tool-Calling Agent on Raspberry Pi 5

AI624 — AI on Edge Devices

## Overview
An edge AI project evaluating a Qwen3-1.7B tool-calling agent on Raspberry Pi 5.

The project explores model quantization, long-context tool calling,
prompt caching, and accuracy evaluation using BFCL tasks.

## Model
- Base model: Qwen3-1.7B
- Quantization: BF16 and Q4_K_M
- Context length: 16,384 tokens
- Serving framework: llama.cpp
- Agent: Agent v5

## Change 4 — Accuracy Results

| Metric | Result |
|---|---|
| Sessions passed | 2/21 (9.52%) |
| Turns passed / reached | 43/85 (50.59%) |
| Turns passed / all turns | 43/103 (41.75%) |
| Context overflow sessions | 4 |
| Calls hitting 2048-token cap | 27 |

The evaluation used the verified Q4_K_M generic-imatrix model
with prompt caching and dropped reasoning history.

## Repository Structure
- `results/` — Evaluation results
- `scripts/` — Supporting scripts
- `notes/` — Project documentation
- `logs/` — Shareable experiment logs

## Hardware
- Raspberry Pi 5 (edge deployment)
- NVIDIA Tesla T4 (host evaluation)
