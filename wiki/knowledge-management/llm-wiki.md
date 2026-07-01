# LLM Wiki

> Sources: Karpathy, 2026-04-02
> Raw: [Karpathy's LLM Wiki Gist](../../raw/2026-06-24-knowledge-management/2026-04-02-karpathy-llm-wiki.md)

## Overview

LLM Wiki is a pattern proposed by Andrej Karpathy for building **compounding, LLM-maintained knowledge bases**. Unlike traditional RAG (retrieve-then-generate at query time), the LLM Wiki pre-compiles knowledge: the LLM ingests sources once, integrates them into interlinked markdown pages, and maintains consistency across the entire wiki. Karpathy's metaphor: "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

## Core Concepts

### Compounding vs Rediscovery

Traditional RAG re-derives knowledge on every query — the LLM must find and piece together fragments from scratch each time. An LLM Wiki **compounds**: cross-references are pre-built, contradictions are pre-flagged, synthesis reflects everything ingested so far. Each new source enriches the whole, rather than being indexed and forgotten until retrieved.

### Three-Layer Architecture

| Layer | Role | Owner |
|-------|------|-------|
| **raw/** | Immutable source material (articles, papers, data) | Human curates; LLM reads only |
| **wiki/** | Compiled, interlinked markdown pages | LLM writes and maintains |
| **Schema** (CLAUDE.md) | Rules and conventions for the LLM | Human + LLM co-evolve |

### Three Core Operations

1. **Ingest**: Source → `raw/` → compiled wiki pages + cascade updates to related articles → updated index + log
2. **Query**: Search index → traverse `[[wiki-links]]` → synthesize answer with citations. Quality answers can be archived back into the wiki.
3. **Lint**: Health-check for broken links, orphans, contradictions, stale claims, missing cross-references

### Key Files

- **`wiki/知识库索引.md`** — Global catalog: one row per article (link + summary + date), grouped by topic. The LLM's primary navigation tool.
- **`wiki/log.md`** — Append-only chronological record of all operations (ingest, query, lint). Parseable with simple Unix tools.

## Why It Works

The maintenance burden of traditional wikis grows faster than their value — humans abandon them because bookkeeping (cross-references, summaries, consistency) is tedious. LLMs don't get bored, can touch 15 files in one pass, and maintain consistency at near-zero cost. The human focuses on curation, direction, and thinking; the LLM handles everything else.

## Applications

- Personal knowledge management (goals, health, self-improvement)
- Deep research over weeks/months with evolving thesis
- Book companion wikis (characters, themes, plot threads)
- Team wikis fed by Slack, meetings, project docs
- Competitive analysis, due diligence, trip planning, course notes

## See Also

- [Vannevar Bush's Memex (1945)](https://en.wikipedia.org/wiki/Memex) — conceptual precursor: personal knowledge store with associative trails
- [Obsidian](https://obsidian.md) — recommended IDE for browsing the wiki; graph view shows structure
- [qmd](https://github.com/tobi/qmd) — local markdown search engine for wiki-scale search

### Related Wiki Articles

- [Building Effective Agents](../agent-engineering/building-effective-agents.md) — an LLM Wiki can track agent design decisions and patterns
- [GPT-3 Paper](../llm-research/gpt3-paper.md) — the kind of source you'd ingest into a research wiki
- [Applied LLMs](../llm-engineering/applied-llms.md) — practical techniques whose learnings compound in a wiki
- [GStack](../agent-engineering/gstack.md) — its `/learn` skill and GBrain are the AI-agent counterpart to LLM Wiki: knowledge that compounds across coding sessions
- [12-Factor Agents](../agent-engineering/twelve-factor-agents.md) — production engineering principles for the kind of systems an LLM Wiki might document
