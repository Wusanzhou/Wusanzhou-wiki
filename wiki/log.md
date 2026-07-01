# Wiki Log

## [2026-06-23] ingest | LLM Wiki
- Initialized wiki structure
- Raw: Karpathy's LLM Wiki gist (2026-04-02)
- Created: knowledge-management/llm-wiki.md

## [2026-06-23] lint | 0 issues found, 0 auto-fixed
- Heuristic: 6 raw topics (building-effective-agents, 12-factor-agents, applied-llms, gpt3-paper, instructgpt-paper, rag-paper) not compiled to wiki
- Heuristic: raw/ courses use non-standard format (Obsidian wikilinks + YAML frontmatter)
- Heuristic: llm-wiki.md is an orphan page (expected for first article)
- Heuristic: missing cross-references between LLM Wiki article and raw/ agent-building resources

## [2026-06-23] ingest | 6 topics batch compile
- Created: agent-engineering/building-effective-agents.md
  - Raw: building-effective-agents (5 learning records)
- Created: agent-engineering/twelve-factor-agents.md
  - Raw: 12-factor-agents (4 learning records)
- Created: llm-engineering/applied-llms.md
  - Raw: applied-llms (1 learning record)
- Created: llm-research/gpt3-paper.md
  - Raw: gpt3-paper (4 learning records)
- Created: llm-research/instructgpt-paper.md
  - Raw: instructgpt-paper (5 learning records)
- Created: llm-research/rag-paper.md
  - Raw: rag-paper (4 learning records)
- Updated: knowledge-management/llm-wiki.md (added cross-references)

## [2026-06-24] ingest | GStack
- Created: agent-engineering/gstack.md
  - Raw: 2026-06-24-gstack.md
- Updated: agent-engineering/building-effective-agents.md (added See Also)
- Updated: agent-engineering/twelve-factor-agents.md (added See Also)

## [2026-06-24] lint | 1 issue found, 1 auto-fixed
- Fixed: knowledge-management/llm-wiki.md — added missing See Also links to GStack and 12-Factor Agents
- Deterministic checks passed: index consistency (8/8), internal links (all valid), raw references (all valid)
- Heuristic: raw/2026-06-27-llm-wiki-obsidian/ course in progress, candidates for future compilation
- Heuristic: llm-research/ articles could benefit from gstack and twelve-factor-agents cross-references (low priority)
- Heuristic: no orphan pages, no factual contradictions, no outdated claims detected

## [2026-06-27] query | Archived: LLM 工程进化链条：从 GPT-3 到 GStack

## [2026-06-27] lint | 1 issue found, 1 auto-fixed
- Formatting fix: archive page llm-engineering-evolution-chain.md had leading spaces before all headings — stripped
- See Also additions: gpt3-paper.md (+12-Factor Agents, +GStack), instructgpt-paper.md (+12-Factor Agents, +GStack), rag-paper.md (+12-Factor Agents, +GStack), applied-llms.md (+GStack)
- Deterministic checks passed: index consistency (9/9), internal links (all valid), raw references (all valid)
- Heuristic: no orphan pages, no factual contradictions, no outdated claims, no missing conflict annotations

## [2026-06-29] query | Archived: Skills vs Agent
- Created: agent-engineering/skills-vs-agent.md

## [2026-06-29] lint | 1 issue found, 1 auto-fixed
- Fixed: wiki/agent-engineering/skills-vs-agent.md — broken Raw field link (wrong path to karpathy raw file)
- Heuristic: 2 archive pages with 0 inbound references (llm-engineering-evolution-chain, skills-vs-agent) — expected for archive pages
- Heuristic: all other articles have ≥2 inbound refs — healthy cross-reference network
- All internal links verified: clean
- All Raw field links verified: clean
- Index consistency verified: 10/10 articles match

## [2026-06-30] ingest | OpenAI News RSS — June 2026 batch
- Raw: 2026-06-30-openai-news/rss.xml + 10 individual article files
- Created: llm-research/gpt-5-6-sol.md
  - Raw: previewing-gpt-5-6-sol
- Created: agent-engineering/openai-agents-research.md
  - Raw: how-agents-are-transforming-work
- Created: llm-research/deployment-simulation.md
  - Raw: deployment-simulation
- Created: agent-engineering/codex-maxxing.md
  - Raw: codex-maxxing-long-running-work
- Created: agent-engineering/openai-acquires-ona.md
  - Raw: openai-to-acquire-ona
- Created: llm-research/life-sci-bench.md
  - Raw: introducing-life-sci-bench
- Created: llm-research/ai-chemist-medicinal-chemistry.md
  - Raw: ai-chemist-improves-reaction
- Created: llm-engineering/daybreak-security-tools.md
  - Raw: daybreak-securing-the-world
- Created: llm-engineering/jalapeno-inference-chip.md
  - Raw: jalapeno-inference-chip
- Created: llm-engineering/bbva-enterprise-ai-banking.md
  - Raw: bbva-enterprise-ai
- Updated: agent-engineering/building-effective-agents.md (added See Also)
- Updated: agent-engineering/twelve-factor-agents.md (added See Also)
- Updated: agent-engineering/gstack.md (added See Also)
- Updated: llm-research/gpt3-paper.md (added See Also)
- Updated: llm-engineering/applied-llms.md (added See Also)

## [2026-06-30] ingest | GStack — comprehensive expansion
- Updated: agent-engineering/gstack.md (from ~150 lines to ~450+ lines, added: Builder Ethos, Skill Deep Dive, Browser Architecture, Power Tools, iOS QA System, Multi-AI Coordination, OpenClaw Integration, Installation)
- Updated: wiki/知识库索引.md (GStack summary)
