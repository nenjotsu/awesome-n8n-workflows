---
title: "Compare token usage paths in n8n support workflows"
summary: "Import a synthetic support-ticket workflow and see which token counts reach the measurement step."
categories: ["observability", "n8n"]
tags: ["ollama", "tokens", "n8n"]
date: 2026-12-25
draft: false
showTableOfContents: false
---

This example sends synthetic support tickets to one local Ollama model through three n8n paths. Compare what the provider reports with what the workflow receives. The setup and limits are documented in the source demo.

- [Download the importable workflow](https://raw.githubusercontent.com/neomundi-io/neomundi-integrations/main/integrations/n8n/examples/06_demo_entreprise_provenance_decompte.json)
- [Read the setup and replay commands](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/n8n/DEMO.md)

The documented replay uses a local model and keeps external measurement submission disabled. The sample shows where token counts are available, missing, or estimated.
