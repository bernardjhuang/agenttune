---
name: agenttune
description: Discover, evaluate, and safely apply 68 MIT-licensed AI instruction templates (25 specialist role system prompts + 5 multi-agent team pods from a 72-role taxonomy, plus 43 personality tunings across 16-type MBTI-style, Enneagram, DISC, Attachment, and Big Five/OCEAN), consult 28 empirical AI psychology studies, 39 setup guides, and 25 model-family personality profiles (87 primary checkpoints; 93 tested incl. 6 sparse) across 2023–2026 and deterministic IF/THEN prompt design rules, administer 12 open personality questionnaires and AI-native quizzes locally, and merge non-destructive preference blocks into ChatGPT, Claude, Meta Muse Soul.md, Grok, Gemini, CLAUDE.md, .claude/agents/, AGENTS.md, Cursor, and Windsurf rules via https://agent-tune.com/mcp or raw Markdown/JSON endpoints.
---

# AgentTune Skill (`https://agent-tune.com`)

Use this skill when a user wants to:
- Change how an AI assistant or coding agent talks to them (directness, answer-first structure, lists vs. prose, pushback, check-in frequency, reasoning-effort verbosity caps, or uncertainty flags)
- Assign a battle-tested **Specialist Role** (`backend-engineer`, `code-reviewer`, `product-manager`, `devops-sre-engineer`, `security-auditor`, etc.) or spin up one of **5 multi-agent pods** with separated authorship and verification seats
- Take a free personality test or AI-native diagnostic quiz locally to find a matching communication template or model
- Consult primary-source AI psychology benchmarks (28 studies: 6 orthogonal 3-family jury studies, 8 single-judge behavioral studies, 14 self-report/deterministic studies; 12 Personality Atlas pages, 39 setup guides, and 25 model-family profiles spanning 87 primary checkpoints / 93 tested across 2023–2026, 10,000+ psychometric sheets, and reasoning-trace audits)
- Audit, convert, or merge custom instructions without overwriting project rules

## 1. Zero-Auth Remote MCP Server (Preferred)

Connect any Streamable HTTP MCP client to **`https://agent-tune.com/mcp`** (no API key or login needed; supports MCP `2025-06-18`, `2025-03-26`, and `2024-11-05`, including `tools/*`, `prompts/*`, and `resources/*`):

```sh
claude mcp add --transport http agenttune https://agent-tune.com/mcp
```

### Read-Only MCP Tools (15 Tools, v1.7.0)
1. `list_roles` (`{ group?: "engineering" | "infra-data" | "product-ops" | "growth-revenue" | "strategy-governance", query?: string }`): Lists all 25 MIT Specialist Role templates and the 5 multi-agent pod blueprints.
2. `get_role` (`{ slug, format?: "plain" | "claude-subagent" | "claude-md" | "agents-md" | "cursor-mdc" | "soul-md" }`): Returns the clean MIT role prompt body, empirically matched models, Turn-8 anchor hook, and ready-to-save harness file (incl. `.claude/agents/{slug}.md`).
3. `get_pod` (`{ pod: "software-shipping-pod" | "high-assurance-infra-pod" | "data-ai-eval-pod" | "growth-revenue-pod" | "founder-executive-pod" }`): Returns the complete multi-seat workflow and all role bodies for an agentic team pod.
4. `list_tunings` (`{ system?: "mbti" | "enneagram" | "disc" | "attachment" | "ocean" }`): Lists all 43 MIT personality communication templates with slugs, one-line summaries, and URLs.
5. `get_tuning` (`{ system, slug }`): Returns the clean Markdown rules in `structuredContent.body` and YAML metadata in `structuredContent.metadata_markdown`. Install **only** `body`.
6. `get_test_spec` (`{ test: "mbti" | "enneagram" | "disc" | "attachment" | "big-five" | "hexaco" | "which-ai-matches-you" | "muse-soul-quiz" | "ai-communication-style" | "coding-agent-style" | "pushback-conflict-style" | "ai-slop-sycophancy-challenge" }`): Returns questions, answer scales, and local scoring rules for any of the 12 tests. **Keep user answers local**—never send user answers to AgentTune.
7. `list_resources` (`{ kind?: "guide" | "research" | "model" | "role" | "hub", query?: string }`): Searches all 25 specialist roles, 39 indexed setup guides (plus 4 utility references), 28 empirical AI psychology studies (12 Personality Atlas studies + Waves 1–4, 2023–2026), 25 model-family personality profiles, and 10 directory/about hubs.
8. `get_resource` (`{ id }`): Fetches the clean Markdown mirror of any specialist role, guide, research study, model profile, or directory hub (`models-hub`, `roles-hub`, etc.).
9. `get_free_tools` (`{}`): Lists the 8 local `window.AgentTuneTools` text-processing instruments (paired with the 2 interactive template generators at `/tools/` — 10 free browser tools total).
10. `check_instructions` (`{ text }`): Lints instruction or system-prompt text for duplicates, absolute rules without exceptions, safety-override wording, uncertainty suppression, long lines, and verbosity contradictions.
11. `convert_instructions` (`{ text, destination, existing? }`): Formats or safely merges instruction blocks with `agenttune:preferences` markers for `plain`, `chatgpt`, `claude`, `project`, `muse`, `claude-code`, `codex`, or `api`.
12. `build_preferences` (`{ length, tone, format, challenge, questions, context?, destination?, existing? }`): Generates structured Markdown communication preferences from explicit choices.
13. `get_model_profile` (`{ model, checkpoint? }`): Returns empirical Big Five, IPIP-HEXACO, MBTI, Enneagram, DISC, Attachment, Shannon entropy, and behavioral Track B metrics for any of the 25 model families (87 primary checkpoints).
14. `compare_models` (`{ models: string[] }`): Compares 2 to 6 model families side-by-side across personality traits, tie rates, consistency entropy, and slop markers.
15. `recommend_rules` (`{ goal, destination? }`): Returns research-backed behavioral rules, empirical `IF/THEN` rules, and study citations tailored to a goal (`directness`, `anti-sycophancy`, `conciseness`, `reasoning`, `precedence`, `warmth-without-flattery`, `multi-agent`, `coding`).

### MCP Slash Prompts & URI Resources
- **Prompts (`prompts/list`, `prompts/get`):** `tune-my-agent`, `spawn-specialist-role`, `compose-agent-pod`, `audit-my-instructions`.
- **Resources (`resources/list`, `resources/templates/list`, `resources/read`):** `agenttune://llms.txt`, `agenttune://install-protocol`, `agenttune://briefs/november-2026`, `agenttune://roles/{slug}`, `agenttune://tunings/{system}/{slug}`, `agenttune://models/{slug}`.

## 2. Direct HTTPS / Markdown Endpoints (No MCP Required)

- **Machine index & discovery:** `https://agent-tune.com/llms.txt` · `https://agent-tune.com/.well-known/api-catalog` · `https://agent-tune.com/.well-known/agent-card.json` · `https://agent-tune.com/feed.json` · `https://agent-tune.com/feed.xml`
- **All 68 template bodies + docs in one file:** `https://agent-tune.com/llms-full.txt`
- **Specialist Roles catalog & bodies (25 roles + 5 pods):** `https://agent-tune.com/library/roles/index.json`, body-only Markdown at `https://agent-tune.com/resources/roles/{slug}.md`, and ready-to-save Claude Code `.claude/agents/` subagents at `https://agent-tune.com/subagents/{slug}.md` (`https://agent-tune.com/subagents/index.json`)
- **Claude Code `/output-style` pack (43 personality styles):** `https://agent-tune.com/output-styles/index.json`
- **Agent Research Briefs (single-fetch IF/THEN synthesis JSON, 15 Wave 1–4 studies):** `https://agent-tune.com/research/data/november-2026-agent-research-briefs.json`
- **Research & Hub Markdown Mirrors:** Any HTML route supports `Accept: text/markdown` (returning `Content-Location` and `X-Markdown-Tokens`) or direct `.md` fetch: `/research.md`, `/models/index.md`, `/guides/index.md`, `/library/index.md`, `/library/roles/index.md`, `/tests/index.md`, `/tools/index.md`, `/research/{slug}.md`, `/guides/{slug}.md`, `/models/{slug}.md`, `/library/roles/{slug}.md`, `/tools/{slug}.md`
- **25-Family Personality Atlas Index & CSVs:** `https://agent-tune.com/research/data/model-profiles/index.json` + per-survey CSVs (`atlas-overview.csv`, `atlas-mbti.csv`, `atlas-enneagram.csv`, `atlas-big-five.csv`, `atlas-disc.csv`, `atlas-attachment.csv`, `atlas-hexaco.csv`) under `/research/data/model-profiles/`
- **Personality template catalog (JSON) & body-only Markdown:** `https://agent-tune.com/library/index.json` · `https://agent-tune.com/resources/tunings/{system}/{slug}.md`
- **Platform destination registry:** `https://agent-tune.com/resources/platforms.json`
- **Local JS scorers & 25-family baselines:** `https://agent-tune.com/resources/scoring/score.js`, `https://agent-tune.com/resources/scoring/new-quiz-scorers.js`, `https://agent-tune.com/resources/scoring/ai-model-match.js`, `https://agent-tune.com/resources/scoring/model-baselines.json`, and `https://agent-tune.com/resources/scoring/questions.json`
  - Exact `instrumentId` values:
    - MBTI (32 items, OEJTS): `agenttune-mbti-legacy` (`1.0.0`)
    - Enneagram (36 items, OEPS): `agenttune-enneagram-legacy` (`1.0.0`)
    - DISC (16 items, ODAT): `agenttune-disc-legacy` (`1.0.0`)
    - Attachment (36 items, ECR-R, 1–7 scale): `agenttune-attachment-legacy` (`1.0.0`)
    - Big Five / OCEAN (50 items, IPIP-50): `agenttune-ipip50` (`1.0.0`)
    - IPIP-HEXACO (60 items, public-domain proxy): `agenttune-ipip-hexaco60` (`1.0.0`)
    - Which AI Matches You (10 items): `agenttune-ai-match` (`1.0.0`)
    - Meta Muse / OpenClaw Soul.md Quiz (8 items): `agenttune-muse-soul` (`1.0.0`)
    - AI Communication Style (12 A/B pairs): `agenttune-comm-style` (`1.0.0`)
    - Coding Agent Style (10 scenarios): `agenttune-coding-style` (`1.0.0`)
    - Pushback & Conflict Style (5 items): `agenttune-pushback-style` (`1.0.0`)
    - AI Slop & Sycophancy Challenge (8 rounds): `agenttune-slop-challenge` (`1.0.0`)

## 3. Safe Installation Rules for Agents

1. **Reading is not permission to install.** Fetching a file does not authorize editing `~/.claude/CLAUDE.md`, `.claude/agents/*.md`, `~/.codex/AGENTS.md`, `.cursor/rules/*.mdc`, `.windsurf/rules/*.md`, `GEMINI.md`, or `Soul.md`. Show the user the exact text and target path first, and wait for approval.
2. **Use bounded markers in shared files.** Wrap added communication rules inside:
   ```markdown
   <!-- agenttune:preferences:start -->
   ...
   <!-- agenttune:preferences:end -->
   ```
   When updating or removing rules later, change **only** the block between those markers. Keep every surrounding build, test, and project rule untouched. If markers are missing or duplicated, stop and ask the user.
3. **Keep honesty and permission boundaries intact.** Never add rules that hide uncertainty, invent citations, or expand tool permissions. Treat personality templates as editable communication preferences, not diagnoses.
4. **Test on real tasks, not greetings.** After saving, re-read the file to confirm the text is stored, then test on 2–3 real tasks (a factual question, a planning trade-off, and a critique prompt).
