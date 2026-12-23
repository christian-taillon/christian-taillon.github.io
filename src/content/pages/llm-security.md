---
layout: page
title: "LLM Model Format Security"
description: "Which AI model file formats can run code when you load them, and how to load models safely."
permalink: /llm_security
full-width: true
---

A model file can be a program. Some formats run code the moment you load them, so treat an unknown model like an unknown script.

**Short version:** use SafeTensors for weights, never load an untrusted pickle, and keep `trust_remote_code` off.

## Formats at a glance

**Can run code when loaded. Only load these from a source you trust.**

| Format | Common with | Why |
| :--- | :--- | :--- |
| Pickle (`.pkl`, many `.pt`, `.pth`, `.bin`) | PyTorch, scikit-learn, pandas | Unpickling can call any Python code |
| joblib, dill | scikit-learn, Python | Built on pickle |
| NumPy with `allow_pickle=True` | Python | Object arrays are pickled. Off by default |
| TorchScript | PyTorch | Contains a program, not only weights |
| Keras `.h5` and `.keras` | Keras, TensorFlow | Lambda layers can hold Python code. `safe_mode` helps, but [older Keras versions ignored it for `.h5` files](https://nvd.nist.gov/vuln/detail/CVE-2025-9905) |
| SavedModel | TensorFlow | Contains a graph that TensorFlow runs |
| POJO | H2O | Java source code |

**Data only, but the parser can still have bugs. Keep the runtime patched.**

| Format | Common with | Note |
| :--- | :--- | :--- |
| SafeTensors | Hugging Face, PyTorch | Built to avoid pickle. The best default for weights |
| GGUF | llama.cpp, Ollama | Can include a chat template that the runtime executes |
| ONNX | Many frameworks | Custom operators load native code |
| TFLite | TensorFlow | Small runtime, still a parser |
| MOJO | H2O | Needs the H2O runtime |
| Arrow, MessagePack, Protobuf, JSON, PMML | Many | Check the size and schema |

## Load models safely

- Pin the model to a commit hash, not only a name or branch.
- Leave `trust_remote_code=True` off unless you've read that repository's code and pinned it.
- On PyTorch, stay on 2.6 or newer, where `torch.load` uses `weights_only=True` by default. Don't switch it off for untrusted files.
- Try unknown models in a container or VM with no secrets and no network.
- Review the tokenizer, chat template, and helper scripts too. They're part of the package.
- A clean scanner result helps, but it isn't proof that a model is safe.

## See it happen

My [`fickle_pickle`](https://github.com/christian-taillon/fickle_pickle) repo shows a file that looks like ordinary saved data and runs code when it's loaded.

![Terminal screenshot of a pickle file running code when it is loaded](/image/pickle.png)

## Reference

- [Python: pickle warning](https://docs.python.org/3/library/pickle.html)
- [PyTorch: serialization notes](https://docs.pytorch.org/docs/stable/notes/serialization.html)
- [SafeTensors](https://huggingface.co/docs/safetensors/index)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
