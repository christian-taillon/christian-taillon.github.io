---
layout: page
title: "LLM / GenAI Developer Interview"
description: "Senior-level questions on LLM security, RAG, quantization, and tool use, with what to listen for."
permalink: /llmappdev
---

Senior-level questions, with what a strong answer covers.

**Jump to:** [Security](#security) · [RAG and search](#rag-and-search) · [Quantization](#quantization) · [Models and tools](#models-and-tools)

## Security

**Why is pickle a risky model format, and what would you use instead?**

- Loading a pickle can run any code
- SafeTensors for weights, GGUF for llama.cpp
- Pinned revisions, and isolated loading for unknown files
- More in [LLM Model Format Security](/llm_security)

**How would you run a local LLM that handles sensitive data?**

- Isolated containers with few privileges and no unneeded network access
- Sign-in, access control, and rate limits in front of the API
- A clear plan for prompt logs: what's kept, where, and for how long
- Patching for the inference server, not only the model

**How do you defend against prompt injection?**

- No single filter solves it, so assume some attempts get through
- Treat retrieved text and tool output as untrusted
- Limit what tools can do, and ask a person before risky actions
- Validate output, log tool calls, and test with real attacks
- Guard models can help as one layer

## RAG and search

**Walk through a production RAG system.**

- Parsing and chunking that fit the documents
- Hybrid search: embeddings plus keywords
- Reranking the top results
- Access rules applied at search time, per user
- Citations, and a good answer when nothing relevant is found

**Dense, sparse, or hybrid search?**

- Dense finds similar meaning. Sparse finds exact terms, such as product codes and CVE IDs
- Hybrid with reranking is a strong default, at the cost of latency
- Exact nearest-neighbor search is fine for small collections. Approximate search scales

**How do you know it works?**

- Separate tests for retrieval (recall@k, precision@k) and for answers (correct, grounded)
- A fixed test set built from real questions
- LLM judges checked against human ratings

## Quantization

**What do you trade when you go from 16-bit to 4-bit?**

- Weights take about a quarter of the memory
- Quality drops a little, and more on small models and hard tasks
- Speed often improves because less memory is moved, but it depends on the hardware and kernels
- Measure on your own task, not only perplexity

**Compare the common methods.**

| Method | What it is | Good for |
| :--- | :--- | :--- |
| GGUF quants | llama.cpp's formats, such as `Q4_K_M` | CPUs, Macs, and mixed CPU and GPU |
| GPTQ | Post-training, uses calibration data | GPU inference |
| AWQ | Post-training, protects the most important weights | GPU inference |
| QLoRA | Fine-tunes small adapters on a 4-bit base | Training on limited memory. It isn't an inference format |

**Red flags:** treating every 4-bit format as the same, skipping calibration, or never measuring quality after the change.

## Models and tools

**Base model or instruct model?**

- Usually the same architecture. The instruct model has extra training to follow directions
- Base models suit completion and custom fine-tuning
- Instruct models need the right chat template

**How do you add tool use to a local model?**

- Clear tool schemas, and grammar or JSON-schema constrained output
- Validate every argument before running anything
- Handle errors, timeouts, and loops
- Give each tool the smallest permissions it needs

## Overall

Look for hands-on examples, honest tradeoffs, and security as part of the design, not a final step.
