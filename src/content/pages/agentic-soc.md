---
layout: page
title: "Agentic SOC Mentors & Helpers"
description: "Security operations automation with AI agents for threat intelligence and SOC efficiency"
permalink: /agentic-soc/
---

An **agentic system** is an LLM plus context, tools, and a loop. Instead of only chatting from training data, it can call APIs, process data, and follow your SOPs. With curated expertise and live data, even a weaker model can add real value.

I've run workshops and given talks on this, including at CactusCon. It hasn't replaced every tool and workflow for me. I keep trying to escape it as my go-to topic, now that every other security professional is suddenly an "AI evangelist" 🙄, but it keeps following me.

<div class="not-prose my-8">
    <iframe class="aspect-video w-full" style="max-width: 800px; margin: 0 auto; display: block;" src="https://www.youtube.com/embed/0WHKTPB-6HA?si=wKnx9u5oim-NHN2X" title="Agentic SOC tools demonstration" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## 🔐 Tools in the demo

| Tool | What the agent uses it for | How it connects |
| :--- | :--- | :--- |
| **ThreatConnect TIP** | Enrich indicators and work with threat intelligence from open source, commercial, and internal sources | My Open WebUI pipeline |
| **Polarity by ThreatConnect** | Search many sources at once and bring back the context | My Open WebUI pipeline |
| **Armis** | Look up assets and vulnerabilities | Armis's own MCP server, through my [MCP-to-OpenAPI proxy](https://github.com/christian-taillon/MCP-to-OpenAPI-Proxy) |

The pipelines tell the model which actions each tool offers and how to call them. They're open source: [Open WebUI Security Pipelines](https://github.com/christian-taillon/open-webui-pipelines).

## 📊 Bridging the skills gap

Many vendors will sell you on these tools replacing humans for about $2k a month of processing. I don't see it. Automation (SOAR) has existed for years.

The real strength is that people can work with complex systems in plain language. An agent can help a junior analyst:

- get the right answer without knowing the query syntax
- run ten searches in the time a person needs for a few
- follow the SOP, with the returned data explained in context

That gives entry-level analysts a direct path to doing valuable work, with less training load on the rest of the team.

## 🎯 Beyond model intelligence

**Our value shouldn't be that we're the best at using a tool that's hard for others. It should be in our outcomes.**

- **Context and tools matter more than model size.** I don't see bigger models or fine-tuning as the main way to make most workflows reliable.
- **Developers have it easier.** An agent can run tests to catch its own mistakes in code. In security operations, we don't yet have tried and true ways to verify an analysis.
- **People still lead.** We look to humans for critical thinking, self-direction, creativity, and resourcefulness.

This is still experimental. I've found it useful, but I don't think we'll be automating away an entire SOC or "vibe-triaging" anytime soon. I do hope we hire more analysts who make a bigger dent in the fight with AI-assisted triage.

## 📚 Resources

- [Open WebUI Security Pipelines](https://github.com/christian-taillon/open-webui-pipelines)
- [MCP-to-OpenAPI Proxy](https://github.com/christian-taillon/MCP-to-OpenAPI-Proxy)
- [My Open WebUI community profile](https://openwebui.com/u/christiant)
- [Slides: Building a Private GenAI Team with Open-Source Models](/download/Building%20a%20Private%20GenAI%20Team%20with%20Open-Source%20Models.pdf), an earlier deck from talks around the Valley
