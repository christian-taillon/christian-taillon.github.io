---
layout: page
title: "Token Guard Filter Pipeline"
description: "An Open WebUI filter that swaps sensitive text for tokens before a prompt leaves your machine."
permalink: /token_guard
---

Token Guard is a filter for Open WebUI. It replaces sensitive text with placeholder tokens before your prompt goes to an outside model, then puts the original text back in the reply.

> **Proof of concept.** Test it with your own data before you rely on it. [Get the code](https://github.com/christian-taillon/open-webui-pipelines/blob/main/filter/tokenGuard.py) or [report an issue](https://github.com/christian-taillon/open-webui-pipelines/issues).

## How it works

1. Checks your prompt against a set of regular expressions.
2. Swaps each match for a token.
3. Sends the cleaned prompt to the model.
4. Restores the original text in the reply you see.

You can change the patterns in the filter's settings to match your own data.

## Demo

![Token Guard replacing sensitive text before it reaches the model](/video/tokenGuard.gif)

- **Off:** personal details go straight to Cloudflare Workers AI.
- **On:** the provider only sees tokens, and you still see the full reply.

## Know the limits

Regular expressions only catch what they describe. Names, context, and unusual formats can get through, so don't treat this as a complete data loss control.

## Planned

- Load patterns from a private repository
- Define patterns in JSON
