# Bridge-Post Format Extension — Design Spec

**Date**: 2026-05-28
**Author**: Yotam Fromm + Claude
**Plugin**: dvar-torah-plugin v4.2 → v5.0
**Status**: Approved

---

## Problem

The dvar-torah plugin writes Torah-first content (source → analysis → insight). יהדוטכנולוגיה posts follow the reverse direction: tech concept → analogy bridge → Jewish source → takeaway. The plugin's wizard asks 8 questions per run, the voice profile system was never built, and setup preferences are orphaned (never read by the wizard).

## Solution

A generic `bridge-post` format that enables "Domain A concept → Domain B source" content. First voice profile: יהדוטכנולוגיה (mined from 26 existing LinkedIn posts). Writing delegated to Gemini 2.5 Flash via API script.

## Design Principles

- **Generic**: the bridge abstraction works for any domain pairing (tech→Torah, sports→Torah, music→Torah)
- **One-shot input**: single description replaces 8-question wizard
- **Separate voice**: each voice profile is independent — no cross-contamination between blog voice and academic voice
- **Gemini writes, Claude orchestrates**: research/analysis stays in Claude agents, final writing goes to Gemini API

---

## 1. Config Schema Extension

```yaml
config:
  language: "he" | "en" | "bilingual"
  format: "bridge-post"
  length: "short"                          # bridge posts: ~300-500 words
  bridge:
    source_domain: "tech"                  # free text domain label
    concept: "linters"                     # specific concept
    web_research: true | false             # enrich with Tavily
    sign_off: "auto"                       # "auto" | "manual" | "none"
  orientation: "philosophy" | "kabbalah" | "hasidut" | "hazal" | "modern"
  topic:
    type: "philosophical"
    value: "ציצית כלינטר"
  thinkers: [...]
  voice_profile: "yahadotech"             # key into voices/ directory
```

## 2. One-Shot Input Model

Instead of the wizard's 8 sequential questions, bridge-post accepts a single natural language description:

```
/dvar-torah format: bridge-post

"לינטרים בעולם הפיתוח שומרים על סטנדרט קוד אחיד.
רוצה לחבר את זה לציצית כלינטר הראשון בעולם"
```

**Inference logic** (Phase 0, inline — no agent needed):

| Field | Inferred from | Fallback |
|-------|--------------|----------|
| `bridge.source_domain` | keyword detection in description | ask user |
| `bridge.concept` | first sentence subject extraction | ask user |
| `orientation` | target reference detection | voice profile default |
| `topic.value` | second sentence / Torah-side content | ask user |
| `thinkers` | voice profile defaults | profile defaults |
| `sign_off` | voice profile setting | "auto" |
| `web_research` | voice profile setting | true |
| `language` | voice profile setting | "he" |

**The skill only asks a question when inference genuinely fails.** When it does ask, it proposes its best guess and asks to confirm — never starts from blank.

## 3. Voice Profile System

New shared infrastructure replacing the broken setup → wizard flow.

### File structure

```
voices/
  ├── default.yaml          # fallback
  ├── yahadotech.yaml       # mined from 26 posts
  └── <custom>.yaml         # user-created profiles
```

### Voice file schema

```yaml
name: "יהדוטכנולוגיה"
mined_from: "google-docs:1NI5-VpdFkgcOrhXjDvbBsqg5TSUbeotJjCzRI4-TJ_8"
mined_date: "2026-05-28"
sample_count: 26

register: "casual-linkedin"
language: "he"

sentence_style:
  avg_length: "short-to-medium"
  structure: "direct, conversational, rhetorical questions"

paragraph_style:
  pattern: "hook → explain → bridge → source → takeaway"
  max_paragraphs: 8-10

tech_integration:
  jargon_style: "natural-mixed"
  examples: ["copilot", "CR", "best practices", "monolith", "microservices"]

torah_integration:
  citation_style: "inline-quoted"       # "ציטוט"(מקור)
  citation_density: "1-2 per post"
  preferred_thinkers: ["רמב״ם", "חז״ל", "משלי", "תהילים"]

tone:
  personal_anecdotes: true
  humor: "light"
  self_reference: "frequent"
  community_address: "direct"           # imperative plural

sign_off:
  prayer_for_soldiers: true
  holiday_awareness: true
  call_to_action: true
  hashtags: ["יהדוטכנולוגיה", "SoftwareEngineering"]

defaults:
  orientation: "philosophy"
  thinkers: ["רמב״ם", "חז״ל"]
  web_research: true
  format_preference: "bridge-post"

writer:
  provider: "gemini"
  model: "gemini-2.5-flash"
  temperature: 0.8
  max_tokens: 2000
```

### Mine-voice skill

New skill: `/dvar-torah:mine-voice`

1. Takes a source: Google Doc ID, folder of markdown files, or output/ directory
2. Reads all pieces, analyzes patterns:
   - Sentence length distribution
   - Hebrew register and formality level
   - Tech term integration style
   - Citation format and density
   - Structural patterns (opening, bridge, closing)
   - Sign-off patterns across calendar contexts
   - Recurring thinkers and sources
3. Generates voice YAML file
4. Presents summary to user for confirmation/tweaks
5. Saves to `voices/<name>.yaml`

Mining methodology follows the academic-writer's process but produces a completely independent voice file.

### Integration with existing formats

The voice profile system also serves existing dvar-torah/post/shiur formats. The wizard reads the active voice profile and uses its `defaults` section to skip questions that already have answers. This fixes the P0 audit finding (setup env vars orphaned).

## 4. Agent Pipeline

### Full pipeline for bridge-post

```
Phase 0 — Parse (inline, no agent)
  └── Extract config from one-line description + voice profile defaults
      Confirm with user only if ambiguous

Phase 1 — Research (parallel, haiku, background)
  ├── domain-researcher [NEW]    ← Tavily search for tech concept
  ├── source-researcher          ← existing, Sefaria for Torah side
  └── previous-analyzer          ← existing, scan output/ for repetition

Phase 2 — Bridge Analysis + Verification (parallel, background)
  ├── bridge-analyzer [NEW]      ← sonnet: find analogy, build bridge points
  └── source-verifier            ← existing, verify Sefaria citations

Phase 3 — Writing (Gemini via script)
  └── bridge-writer [NEW]        ← haiku agent assembles prompt, calls Gemini
      └── sign-off               ← inline, calendar-aware closing
```

### New agents

#### domain-researcher (haiku)

- **Input**: `bridge.concept`, `bridge.source_domain`
- **Action**: Tavily web search for the concept — what it is, why it matters, common usage, industry context
- **Output**: structured YAML — definition, key points, real-world examples
- **Skip condition**: if `web_research: false`, use LLM knowledge and return a lighter summary
- **Fallback**: if Tavily unavailable, fall back to LLM knowledge with `[WEB_UNVERIFIED]` marker

#### bridge-analyzer (sonnet)

- **Input**: domain-researcher results + source-researcher results
- **Action**: creative mapping — find the strongest analogy points between the two domains
- **Output**: 2-3 bridge points ranked by strength, with recommended primary analogy
- **Not a philosophical deep-dive** — a creative mapping exercise
- **Example output**: "Linter enforces code standards → Tzitzit reminds of mitzvot → both are ambient, always-on, wearable guardrails"

#### bridge-writer (haiku orchestrator → Gemini writer)

- **Input**: all Phase 1+2 results + voice profile + template
- **Action**:
  1. Assembles a writing prompt from voice profile + research bundle + template
  2. Calls `python scripts/gemini_writer.py` with assembled prompt
  3. Receives generated post from Gemini
  4. Light validation: structure matches template, citations present, word count in range
  5. Generates sign-off using `get_current_calendar()` + voice profile sign-off rules
  6. Appends sign-off + hashtags
  7. Saves to output path
- **Why haiku**: the Claude agent is assembling/validating, not writing. Gemini does the creative work.

### Reused agents (unchanged)

- **source-researcher**: same Sefaria search flow, receives Torah-side topic
- **source-verifier**: same citation verification with 3-tier fallback (MCP → REST → `[UNVERIFIED]`)
- **previous-analyzer**: same pattern scan of output/ to avoid repetition

## 5. Gemini Writer Script

### `scripts/gemini_writer.py`

New Python script, follows `sefaria_api.py` patterns:

```
python scripts/gemini_writer.py \
  --voice voices/yahadotech.yaml \
  --format bridge-post \
  --research-bundle /tmp/research-bundle.json
```

**Behavior**:
- Reads voice profile YAML → constructs system prompt with voice rules
- Reads research bundle JSON → constructs user prompt with all research results
- Reads template from `references/bridge-post-template.md` → adds structural guidance
- Calls Gemini 2.5 Flash API (`generativelanguage.googleapis.com`)
- Returns generated post text to stdout
- API key from `$GEMINI_API_KEY` env var
- Error handling: retry with exponential backoff (3 attempts), timeout 60s
- Rate limiting awareness
- No pip dependencies beyond `google-generativeai` (or raw REST with `urllib`)

### Model configuration

Read from voice profile `writer` section:
- `provider`: "gemini" (extensible to "claude", "openai" in future)
- `model`: "gemini-2.5-flash"
- `temperature`: 0.8
- `max_tokens`: 2000

## 6. Bridge-Post Template

### `references/bridge-post-template.md`

```markdown
# [series-name] #[number] — [catchy-title]

[Tech hook — 1-2 sentences that grab a developer's attention.
Start with the tech concept, not Torah.]

[Tech explanation — what is the concept, why it matters in the
industry. 1-2 short paragraphs. Use real tech terms naturally.]

[Bridge — THE pivot sentence. This is the creative core.
One sentence that connects the tech world to the Torah world.
Must feel natural, not forced.]

[Torah source — inline quoted citation with reference.
"ציטוט מדויק"(ספר, פרק, פסוק).
1-2 paragraphs exploring the analogy through the Jewish source.]

[Takeaway — personal reflection, call to action, or open question.
2-3 sentences. Speak directly to the reader.]

[Sign-off — calendar-aware, contextual. See sign-off rules.]

[Hashtags from voice profile]
```

### Word count target: 300-500 words

### Sign-off rules

| Condition | Pattern |
|-----------|---------|
| Within 2 weeks of חג | "שיהיה חג שמח..." / specific greeting |
| Friday post | "שבת שלום לכולם" |
| ימים נוראים period | "גמר חתימה טובה" / "שנה טובה" |
| Default | "עם תפילה להצלחת החיילים, המדינה ולהחזרת החטופים" |
| Always | Community call to action |

Sign-offs stack: a Friday post before Pesach gets both שבת שלום and חג שמח.

Calendar detection via `mcp__claude_ai_Sefaria__get_current_calendar()`.

## 7. Output

### Path

```
output/divrei-torah/bridge-posts/YYYY-MM-DD-<concept-slug>.md
```

### Frontmatter

```yaml
---
date: YYYY-MM-DD
format: bridge-post
language: he
voice_profile: yahadotech
bridge:
  source_domain: tech
  concept: linters
orientation: hazal
topic: ציצית כלינטר
thinkers: [חז״ל]
sources_count: 2
agents_used: [domain-researcher, source-researcher, bridge-analyzer, bridge-writer]
writer_model: gemini-2.5-flash
---
```

## 8. P0 Fixes Absorbed

These audit findings are fixed as part of this work:

1. **Wire preferences into wizard**: the voice profile `defaults` section replaces orphaned env vars. Wizard reads voice profile first, skips questions with defaults.
2. **Create voice profile system**: `voices/` directory + mine-voice skill + schema — new shared infrastructure.
3. **Fix MCP package names**: update root `.mcp.json` during implementation.

## 9. New Files Summary

| File | Type | Description |
|------|------|-------------|
| `skills/mine-voice/SKILL.md` | skill | One-time voice extraction from existing posts |
| `agents/domain-researcher.md` | agent | Tavily web search for source-domain concepts |
| `agents/bridge-analyzer.md` | agent | Analogy mapping between domains |
| `agents/bridge-writer.md` | agent | Prompt assembly → Gemini API call → validation |
| `scripts/gemini_writer.py` | script | Gemini API client for writing |
| `voices/yahadotech.yaml` | config | Mined voice profile for יהדוטכנולוגיה |
| `voices/default.yaml` | config | Fallback voice profile |
| `skills/compose/references/bridge-post-template.md` | template | Post structure template |

## 10. Modified Files Summary

| File | Change |
|------|--------|
| `skills/compose/SKILL.md` | Add bridge-post pipeline branch (Phase 0-3) |
| `skills/wizard/SKILL.md` | Add bridge-post wizard flow + voice profile loading |
| `skills/setup/SKILL.md` | Replace env vars with voice profile creation |
| `CLAUDE.md` | Add bridge-post format, new agents, updated agent count |
| `settings.json` | Add Bash permission for gemini_writer.py |
| `.mcp.json` (root) | Fix broken MCP package names |
| `package.json` | Bump to v5.0, add google-generativeai to optional deps |

## 11. Dependencies

- **Gemini API**: `$GEMINI_API_KEY` env var, model `gemini-2.5-flash`
- **Tavily**: for domain-researcher web search (existing dependency via tavily-cli)
- **Sefaria MCP**: existing, unchanged
- **Python**: `google-generativeai` package (or raw REST — TBD in implementation)
