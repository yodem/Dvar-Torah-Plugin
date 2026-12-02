# Bridge-Post Format Extension — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a generic `bridge-post` format to the dvar-torah plugin that enables "Domain A concept → Domain B source" content, with Gemini 2.5 Flash as the writer model.

**Architecture:** Claude orchestrates research (Sefaria MCP + Tavily web search) and analysis (bridge-analogy mapping) via parallel agents, then delegates final writing to Gemini API via a Python script. A voice profile system provides per-format voice/tone/defaults, replacing the broken setup env vars.

**Tech Stack:** Python 3 (urllib, json, yaml via PyYAML-free parser), Gemini REST API, Sefaria MCP, Tavily CLI, Claude Code plugin system (skills, agents, hooks).

**Testing note:** TDD applies to `gemini_writer.py` (prompt assembly, env vars, retry logic with mocked HTTP). Agent and pipeline tests are schema-validation only (frontmatter, word count, citation patterns) — do not assert on LLM-generated Hebrew content.

**Scope:** Bridge-post feature + P0 audit fixes (hook validator, root `.mcp.json` cleanup, voice profile replacing orphaned env vars). Mine-voice skill is deferred to a follow-up plan — `yahadotech.yaml` is hand-written from existing analysis.

---

## File Map

### New files

| File | Responsibility |
|------|---------------|
| `plugins/dvar-torah-plugin/voices/default.yaml` | Fallback voice profile with sensible defaults |
| `plugins/dvar-torah-plugin/voices/yahadotech.yaml` | Mined voice profile for יהדוטכנולוגיה posts |
| `plugins/dvar-torah-plugin/scripts/gemini_writer.py` | Gemini 2.5 Flash API client — reads voice + bundle, returns post text |
| `plugins/dvar-torah-plugin/agents/domain-researcher.md` | Tavily web search agent for source-domain concepts |
| `plugins/dvar-torah-plugin/agents/bridge-analyzer.md` | Analogy mapping agent between two domains |
| `plugins/dvar-torah-plugin/agents/bridge-writer.md` | Prompt assembly + Gemini call + validation agent |
| `plugins/dvar-torah-plugin/skills/compose/references/bridge-post-template.md` | Post structure template |
| `plugins/dvar-torah-plugin/tests/test_gemini_writer.py` | Unit tests for gemini_writer.py |
| `plugins/dvar-torah-plugin/tests/test_validate_output.py` | Tests for hook validator format-awareness |

### Modified files

| File | Change |
|------|--------|
| `plugins/dvar-torah-plugin/hooks/validate-output.sh` | Read frontmatter `format:`, skip sources-section check for `bridge-post` |
| `plugins/dvar-torah-plugin/skills/compose/SKILL.md` | Add bridge-post pipeline branch (Phase 0-3) |
| `plugins/dvar-torah-plugin/skills/wizard/SKILL.md` | Add bridge-post flow + voice profile loading |
| `plugins/dvar-torah-plugin/commands/dvar-torah.md` | Add bridge-post format docs and examples |
| `plugins/dvar-torah-plugin/settings.json` | Add new agents to agent routing |
| `plugins/dvar-torah-plugin/CLAUDE.md` | Add bridge-post format, new agents, updated counts |
| `plugins/dvar-torah-plugin/.claude-plugin/plugin.json` | Bump version to 5.0.0 |
| `package.json` | Bump version to 5.0.0, remove engines field |
| `.mcp.json` (root) | Delete broken `sequential-thinking` and `memory` entries |

---

### Task 1: Voice Profile Schema + Default Profile

**Files:**
- Create: `plugins/dvar-torah-plugin/voices/default.yaml`

- [ ] **Step 1: Create the voices directory**

Run: `mkdir -p plugins/dvar-torah-plugin/voices`

- [ ] **Step 2: Write the default voice profile**

```yaml
# plugins/dvar-torah-plugin/voices/default.yaml
name: "default"
mined_from: "manual"
mined_date: "2026-05-28"
sample_count: 0

register: "formal-academic"
language: "he"

sentence_style:
  avg_length: "medium"
  structure: "structured, analytical"

paragraph_style:
  pattern: "question → sources → analysis → synthesis"
  max_paragraphs: 15

torah_integration:
  citation_style: "inline-quoted"
  citation_density: "3-5 per piece"
  preferred_thinkers: []

tone:
  personal_anecdotes: false
  humor: "none"
  self_reference: "rare"
  community_address: "formal"

sign_off:
  prayer_for_soldiers: false
  holiday_awareness: true
  call_to_action: false
  hashtags: []

defaults:
  orientation: "philosophy"
  thinkers: []
  web_research: false
  format_preference: "dvar-torah"

writer:
  provider: "claude"
  model: "opus"
  temperature: 0.7
  max_tokens: 4000
```

- [ ] **Step 3: Commit**

```bash
git add plugins/dvar-torah-plugin/voices/default.yaml
git commit -m "feat: add voice profile schema with default profile"
```

---

### Task 2: יהדוטכנולוגיה Voice Profile

**Files:**
- Create: `plugins/dvar-torah-plugin/voices/yahadotech.yaml`

- [ ] **Step 1: Write the yahadotech voice profile**

Hand-written from analysis of 26 existing LinkedIn posts in Google Doc `1NI5-VpdFkgcOrhXjDvbBsqg5TSUbeotJjCzRI4-TJ_8`.

```yaml
# plugins/dvar-torah-plugin/voices/yahadotech.yaml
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
  pattern: "tech-hook → tech-explanation → bridge-sentence → torah-source → takeaway"
  max_paragraphs: 8-10

tech_integration:
  jargon_style: "natural-mixed"
  examples:
    - "copilot"
    - "CR"
    - "best practices"
    - "monolith"
    - "microservices"
    - "lint"
    - "pipeline"
    - "refactor"
    - "daily"
    - "sprint"
    - "OOP"
    - "async"
    - "deploy"
    - "MCP"

torah_integration:
  citation_style: "inline-quoted"
  citation_density: "1-2 per post"
  citation_format: "\"ציטוט\"(ספר, פרק, פסוק)"
  preferred_thinkers:
    - "רמב״ם"
    - "חז״ל"
    - "משלי"
    - "תהילים"
    - "מסכת אבות"

tone:
  personal_anecdotes: true
  humor: "light"
  self_reference: "frequent"
  community_address: "direct-imperative-plural"
  opening_patterns:
    - "כולנו מכירים את..."
    - "בעולם הפיתוח..."
    - "איזה כיף זה..."
    - "כשאנו רוצים..."
  bridge_patterns:
    - "בשביל זה היהדות מציעה..."
    - "גם ביהדות..."
    - "היהדות באה להגיד לנו ש..."
    - "זה בעצם הסיפור של..."
  closing_patterns:
    - "שנזכה כולנו..."
    - "בעז\"ה ש..."
    - "אשמח לשמוע..."

sign_off:
  prayer_for_soldiers: true
  holiday_awareness: true
  call_to_action: true
  call_to_action_patterns:
    - "אשמח לשמוע איך אתם..."
    - "תעקבו, תגיבו, תציעו תכנים"
    - "מה אתם חושבים?"
  hashtags:
    - "יהדוטכנולוגיה"
    - "SoftwareEngineering"

defaults:
  orientation: "philosophy"
  thinkers:
    - "רמב״ם"
    - "חז״ל"
  web_research: true
  format_preference: "bridge-post"

writer:
  provider: "gemini"
  model: "gemini-2.5-flash"
  temperature: 0.8
  max_tokens: 2000
```

- [ ] **Step 2: Commit**

```bash
git add plugins/dvar-torah-plugin/voices/yahadotech.yaml
git commit -m "feat: add yahadotech voice profile from 26 LinkedIn posts"
```

---

### Task 3: Gemini Writer Script — Tests

**Files:**
- Create: `plugins/dvar-torah-plugin/tests/test_gemini_writer.py`

- [ ] **Step 1: Create the tests directory**

Run: `mkdir -p plugins/dvar-torah-plugin/tests`

- [ ] **Step 2: Write failing tests for gemini_writer.py**

```python
# plugins/dvar-torah-plugin/tests/test_gemini_writer.py
"""Tests for gemini_writer.py — prompt assembly, env vars, retry logic."""

import json
import os
import sys
import tempfile
import unittest
from unittest.mock import patch, MagicMock

# Add scripts dir to path
sys.path.insert(0, os.path.join(os.path.dirname(__file__), '..', 'scripts'))


class TestLoadVoiceProfile(unittest.TestCase):
    def test_loads_yaml_file(self):
        from gemini_writer import load_voice_profile
        voice_dir = os.path.join(os.path.dirname(__file__), '..', 'voices')
        profile = load_voice_profile(os.path.join(voice_dir, 'default.yaml'))
        self.assertEqual(profile['name'], 'default')
        self.assertEqual(profile['language'], 'he')

    def test_missing_file_raises(self):
        from gemini_writer import load_voice_profile
        with self.assertRaises(FileNotFoundError):
            load_voice_profile('/nonexistent/path.yaml')


class TestBuildSystemPrompt(unittest.TestCase):
    def test_includes_voice_register(self):
        from gemini_writer import build_system_prompt
        profile = {
            'name': 'test',
            'register': 'casual-linkedin',
            'language': 'he',
            'sentence_style': {'avg_length': 'short', 'structure': 'direct'},
            'paragraph_style': {'pattern': 'hook → bridge', 'max_paragraphs': 10},
            'tone': {'personal_anecdotes': True, 'humor': 'light',
                     'self_reference': 'frequent', 'community_address': 'direct'},
            'torah_integration': {'citation_style': 'inline-quoted',
                                  'citation_density': '1-2 per post',
                                  'preferred_thinkers': ['רמב״ם']},
        }
        template = "# [title]\n[content]"
        prompt = build_system_prompt(profile, template)
        self.assertIn('casual-linkedin', prompt)
        self.assertIn('רמב״ם', prompt)
        self.assertIn('hook → bridge', prompt)

    def test_includes_template(self):
        from gemini_writer import build_system_prompt
        profile = {'name': 'x', 'register': 'formal', 'language': 'he',
                   'sentence_style': {}, 'paragraph_style': {},
                   'tone': {}, 'torah_integration': {}}
        template = "## TEMPLATE_MARKER"
        prompt = build_system_prompt(profile, template)
        self.assertIn('TEMPLATE_MARKER', prompt)


class TestBuildUserPrompt(unittest.TestCase):
    def test_includes_research_bundle_fields(self):
        from gemini_writer import build_user_prompt
        bundle = {
            'domain_research': {'concept': 'linters', 'definition': 'static analysis'},
            'sources': [{'ref': 'Sotah 17a', 'quote': 'תכלת'}],
            'bridge_analysis': {'primary': 'linter == tzitzit'},
            'sign_off': 'שבת שלום',
        }
        prompt = build_user_prompt(bundle)
        self.assertIn('linters', prompt)
        self.assertIn('Sotah 17a', prompt)
        self.assertIn('linter == tzitzit', prompt)
        self.assertIn('שבת שלום', prompt)


class TestCallGeminiAPI(unittest.TestCase):
    @patch('gemini_writer.urllib.request.urlopen')
    def test_successful_call(self, mock_urlopen):
        from gemini_writer import call_gemini_api
        mock_response = MagicMock()
        mock_response.read.return_value = json.dumps({
            'candidates': [{'content': {'parts': [{'text': '# Post content'}]}}]
        }).encode()
        mock_response.__enter__ = lambda s: s
        mock_response.__exit__ = MagicMock(return_value=False)
        mock_urlopen.return_value = mock_response

        result = call_gemini_api('system prompt', 'user prompt',
                                 model='gemini-2.5-flash', api_key='test-key',
                                 temperature=0.8, max_tokens=2000)
        self.assertEqual(result, '# Post content')

    def test_missing_api_key_raises(self):
        from gemini_writer import call_gemini_api
        with patch.dict(os.environ, {}, clear=True):
            with self.assertRaises(ValueError):
                call_gemini_api('sys', 'usr', model='gemini-2.5-flash',
                                api_key=None, temperature=0.8, max_tokens=2000)

    @patch('gemini_writer.urllib.request.urlopen')
    def test_retry_on_429(self, mock_urlopen):
        from gemini_writer import call_gemini_api
        import urllib.error
        error_429 = urllib.error.HTTPError(
            'url', 429, 'rate limited', {}, None)
        success_response = MagicMock()
        success_response.read.return_value = json.dumps({
            'candidates': [{'content': {'parts': [{'text': 'ok'}]}}]
        }).encode()
        success_response.__enter__ = lambda s: s
        success_response.__exit__ = MagicMock(return_value=False)
        mock_urlopen.side_effect = [error_429, success_response]

        result = call_gemini_api('sys', 'usr', model='gemini-2.5-flash',
                                 api_key='key', temperature=0.8, max_tokens=2000)
        self.assertEqual(result, 'ok')
        self.assertEqual(mock_urlopen.call_count, 2)


if __name__ == '__main__':
    unittest.main()
```

- [ ] **Step 3: Run tests to verify they fail**

Run: `cd plugins/dvar-torah-plugin && python -m pytest tests/test_gemini_writer.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'gemini_writer'`

- [ ] **Step 4: Commit failing tests**

```bash
git add plugins/dvar-torah-plugin/tests/test_gemini_writer.py
git commit -m "test: add failing tests for gemini_writer.py"
```

---

### Task 4: Gemini Writer Script — Implementation

**Files:**
- Create: `plugins/dvar-torah-plugin/scripts/gemini_writer.py`

- [ ] **Step 1: Write the Gemini writer script**

```python
#!/usr/bin/env python3
"""
Gemini API writer for dvar-torah plugin bridge-post format.

Usage:
  python scripts/gemini_writer.py \
    --voice voices/yahadotech.yaml \
    --template references/bridge-post-template.md \
    --bundle /tmp/research-bundle.json

Reads $GEMINI_API_KEY from environment.
Uses only stdlib (urllib, json) — zero pip dependencies.
"""

import argparse
import json
import os
import sys
import time
import urllib.parse
import urllib.request
import urllib.error


GEMINI_API_BASE = "https://generativelanguage.googleapis.com/v1beta/models"
TIMEOUT = 60
MAX_RETRIES = 3


def load_voice_profile(path: str) -> dict:
    """Load a YAML voice profile using a minimal stdlib parser."""
    if not os.path.isfile(path):
        raise FileNotFoundError(f"Voice profile not found: {path}")
    with open(path, 'r', encoding='utf-8') as f:
        content = f.read()
    return _parse_simple_yaml(content)


def _parse_simple_yaml(text: str) -> dict:
    """Minimal YAML parser for voice profiles — handles scalars, lists, nested maps.
    Not a full YAML parser. Sufficient for the voice profile schema."""
    import re
    result = {}
    stack = [(result, -1)]
    lines = text.split('\n')
    for line in lines:
        stripped = line.rstrip()
        if not stripped or stripped.startswith('#'):
            continue
        indent = len(line) - len(line.lstrip())
        content = stripped.lstrip()
        while len(stack) > 1 and indent <= stack[-1][1]:
            stack.pop()
        current = stack[-1][0]
        if content.startswith('- '):
            value = content[2:].strip().strip('"').strip("'")
            if isinstance(current, dict):
                last_key = list(current.keys())[-1] if current else None
                if last_key and isinstance(current[last_key], list):
                    current[last_key].append(value)
            elif isinstance(current, list):
                current.append(value)
        elif ':' in content:
            key, _, val = content.partition(':')
            key = key.strip().strip('"').strip("'")
            val = val.strip()
            if val == '' or val == '|':
                next_line_idx = lines.index(line) + 1 if line in lines else -1
                if next_line_idx < len(lines):
                    next_stripped = lines[next_line_idx].lstrip()
                    if next_stripped.startswith('- '):
                        current[key] = []
                        stack.append((current, indent))
                    else:
                        current[key] = {}
                        stack.append((current[key], indent))
                else:
                    current[key] = {}
                    stack.append((current[key], indent))
            else:
                val = val.strip('"').strip("'")
                if val.lower() == 'true':
                    val = True
                elif val.lower() == 'false':
                    val = False
                elif val.isdigit():
                    val = int(val)
                current[key] = val
    return result


def build_system_prompt(profile: dict, template: str) -> str:
    """Build a system prompt from voice profile + template."""
    parts = []
    parts.append(f"You are a blog post writer. Write in the following voice and style:")
    parts.append(f"")
    parts.append(f"Register: {profile.get('register', 'formal')}")
    parts.append(f"Language: {profile.get('language', 'he')}")

    ss = profile.get('sentence_style', {})
    if ss:
        parts.append(f"Sentence style: {ss.get('avg_length', '')}, {ss.get('structure', '')}")

    ps = profile.get('paragraph_style', {})
    if ps:
        parts.append(f"Paragraph pattern: {ps.get('pattern', '')}")
        parts.append(f"Max paragraphs: {ps.get('max_paragraphs', 10)}")

    tone = profile.get('tone', {})
    if tone:
        parts.append(f"Personal anecdotes: {'yes' if tone.get('personal_anecdotes') else 'no'}")
        parts.append(f"Humor: {tone.get('humor', 'none')}")
        parts.append(f"Self-reference: {tone.get('self_reference', 'rare')}")
        parts.append(f"Community address: {tone.get('community_address', 'formal')}")

    ti = profile.get('torah_integration', {})
    if ti:
        parts.append(f"Citation style: {ti.get('citation_style', 'inline')}")
        parts.append(f"Citation density: {ti.get('citation_density', '1-2')}")
        thinkers = ti.get('preferred_thinkers', [])
        if thinkers:
            parts.append(f"Preferred thinkers: {', '.join(thinkers)}")

    parts.append(f"")
    parts.append(f"Follow this template structure:")
    parts.append(template)

    return '\n'.join(parts)


def build_user_prompt(bundle: dict) -> str:
    """Build a user prompt from the research bundle."""
    parts = []
    parts.append("Write a bridge-post based on the following research:\n")

    dr = bundle.get('domain_research', {})
    if dr:
        parts.append(f"## Tech Concept")
        parts.append(f"Concept: {dr.get('concept', '')}")
        parts.append(f"Definition: {dr.get('definition', '')}")
        if dr.get('key_points'):
            parts.append(f"Key points: {json.dumps(dr['key_points'], ensure_ascii=False)}")
        parts.append("")

    sources = bundle.get('sources', [])
    if sources:
        parts.append(f"## Torah Sources")
        for s in sources:
            parts.append(f"- {s.get('ref', '')}: \"{s.get('quote', '')}\"")
        parts.append("")

    ba = bundle.get('bridge_analysis', {})
    if ba:
        parts.append(f"## Bridge Analysis")
        parts.append(f"Primary analogy: {ba.get('primary', '')}")
        if ba.get('secondary_points'):
            for p in ba['secondary_points']:
                parts.append(f"- {p}")
        parts.append("")

    sign_off = bundle.get('sign_off', '')
    if sign_off:
        parts.append(f"## Sign-off")
        parts.append(sign_off)

    return '\n'.join(parts)


def call_gemini_api(system_prompt: str, user_prompt: str, *,
                    model: str, api_key: str | None,
                    temperature: float, max_tokens: int) -> str:
    """Call Gemini REST API and return generated text."""
    if not api_key:
        raise ValueError("GEMINI_API_KEY is not set. Export it in your shell profile.")

    url = f"{GEMINI_API_BASE}/{model}:generateContent?key={api_key}"
    payload = {
        "system_instruction": {"parts": [{"text": system_prompt}]},
        "contents": [{"parts": [{"text": user_prompt}]}],
        "generationConfig": {
            "temperature": temperature,
            "maxOutputTokens": max_tokens,
        }
    }
    data = json.dumps(payload).encode()
    req = urllib.request.Request(url, data=data,
                                headers={"Content-Type": "application/json"})

    for attempt in range(MAX_RETRIES):
        try:
            with urllib.request.urlopen(req, timeout=TIMEOUT) as r:
                body = json.loads(r.read().decode())
                return body['candidates'][0]['content']['parts'][0]['text']
        except urllib.error.HTTPError as e:
            if e.code == 429 and attempt < MAX_RETRIES - 1:
                wait = 2 ** attempt
                print(f"Rate limited, retrying in {wait}s...", file=sys.stderr)
                time.sleep(wait)
                continue
            raise


def main():
    parser = argparse.ArgumentParser(description="Gemini writer for dvar-torah bridge-posts")
    parser.add_argument('--voice', required=True, help='Path to voice profile YAML')
    parser.add_argument('--template', required=True, help='Path to template markdown')
    parser.add_argument('--bundle', required=True, help='Path to research bundle JSON')
    args = parser.parse_args()

    profile = load_voice_profile(args.voice)
    with open(args.template, 'r', encoding='utf-8') as f:
        template = f.read()
    with open(args.bundle, 'r', encoding='utf-8') as f:
        bundle = json.load(f)

    writer_cfg = profile.get('writer', {})
    model = writer_cfg.get('model', 'gemini-2.5-flash')
    temperature = writer_cfg.get('temperature', 0.8)
    max_tokens = writer_cfg.get('max_tokens', 2000)
    api_key = os.environ.get('GEMINI_API_KEY')

    system_prompt = build_system_prompt(profile, template)
    user_prompt = build_user_prompt(bundle)

    result = call_gemini_api(system_prompt, user_prompt,
                             model=model, api_key=api_key,
                             temperature=temperature, max_tokens=max_tokens)
    print(result)


if __name__ == '__main__':
    main()
```

- [ ] **Step 2: Run tests to verify they pass**

Run: `cd plugins/dvar-torah-plugin && python -m pytest tests/test_gemini_writer.py -v`
Expected: All 6 tests PASS

- [ ] **Step 3: Verify script runs with --help**

Run: `python plugins/dvar-torah-plugin/scripts/gemini_writer.py --help`
Expected: Shows usage with `--voice`, `--template`, `--bundle` arguments

- [ ] **Step 4: Commit**

```bash
git add plugins/dvar-torah-plugin/scripts/gemini_writer.py
git commit -m "feat: add Gemini 2.5 Flash writer script for bridge-posts"
```

---

### Task 5: Fix Hook Validator for Bridge-Post Format

**Files:**
- Modify: `plugins/dvar-torah-plugin/hooks/validate-output.sh:15-35`
- Create: `plugins/dvar-torah-plugin/tests/test_validate_output.py`

- [ ] **Step 1: Write failing test for hook validator**

```python
# plugins/dvar-torah-plugin/tests/test_validate_output.py
"""Tests for validate-output.sh hook — bridge-post format awareness."""

import json
import os
import subprocess
import tempfile
import unittest

HOOK = os.path.join(os.path.dirname(__file__), '..', 'hooks', 'validate-output.sh')


def run_hook(file_path: str, content: str) -> tuple[int, str]:
    """Write content to file, run hook with simulated tool_input, return (exit_code, stdout)."""
    os.makedirs(os.path.dirname(file_path), exist_ok=True)
    with open(file_path, 'w', encoding='utf-8') as f:
        f.write(content)
    hook_input = json.dumps({"tool_input": {"file_path": file_path}})
    result = subprocess.run(
        ['bash', HOOK], input=hook_input, capture_output=True, text=True)
    return result.returncode, result.stdout


class TestBridgePostValidation(unittest.TestCase):
    def setUp(self):
        self.tmpdir = tempfile.mkdtemp()
        self.output_dir = os.path.join(self.tmpdir, 'output', 'divrei-torah', 'bridge-posts')

    def test_bridge_post_passes_without_sources_section(self):
        """Bridge-posts use inline citations — no ## מראי מקומות required."""
        path = os.path.join(self.output_dir, '2026-05-28-linters.md')
        content = '---\nformat: bridge-post\n---\n# יהדוטכנולוגיה #5\nלינט של העליון\n\"תכלת\"(סוטה י״ז א)\nתורה\n'
        code, stdout = run_hook(path, content)
        self.assertEqual(code, 0, f"Hook should pass for bridge-post, got: {stdout}")

    def test_dvar_torah_still_requires_sources_section(self):
        """Traditional formats still require ## מראי מקומות."""
        path = os.path.join(self.output_dir, '..', 'dvar-torah', '2026-05-28-test.md')
        content = '---\nformat: dvar-torah\n---\n# Test\nsome text with תורה\n'
        code, stdout = run_hook(path, content)
        self.assertEqual(code, 2, "Hook should block dvar-torah without sources section")

    def test_no_format_defaults_to_strict(self):
        """Files without format: in frontmatter get strict validation."""
        path = os.path.join(self.output_dir, '..', 'posts', '2026-05-28-test.md')
        content = '---\ntopic: test\n---\n# Test\nsome text with תורה\n'
        code, stdout = run_hook(path, content)
        self.assertEqual(code, 2, "Hook should block files without format when missing sources")


if __name__ == '__main__':
    unittest.main()
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `cd plugins/dvar-torah-plugin && python -m pytest tests/test_validate_output.py -v`
Expected: `test_bridge_post_passes_without_sources_section` FAILS (hook blocks because no sources section)

- [ ] **Step 3: Modify validate-output.sh to be format-aware**

In `plugins/dvar-torah-plugin/hooks/validate-output.sh`, replace the sources section check (lines 32-34) with format-aware logic:

Replace this block (lines 31-34):
```bash
# 2. Must have a sources / מראי מקומות section
if ! echo "$CONTENT" | grep -qiE '## מראי מקומות|## Sources|## Bibliography|## מקורות'; then
  ERRORS+=("missing sources section (## מראי מקומות or ## Sources)")
fi
```

With:
```bash
# 2. Must have a sources section (unless bridge-post format which uses inline citations)
FORMAT=$(echo "$CONTENT" | head -20 | grep -oP '^format:\s*\K.*' || echo "")
if [[ "$FORMAT" != "bridge-post" ]]; then
  if ! echo "$CONTENT" | grep -qiE '## מראי מקומות|## Sources|## Bibliography|## מקורות'; then
    ERRORS+=("missing sources section (## מראי מקומות or ## Sources)")
  fi
fi
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `cd plugins/dvar-torah-plugin && python -m pytest tests/test_validate_output.py -v`
Expected: All 3 tests PASS

- [ ] **Step 5: Commit**

```bash
git add plugins/dvar-torah-plugin/hooks/validate-output.sh plugins/dvar-torah-plugin/tests/test_validate_output.py
git commit -m "fix: make output hook format-aware for bridge-post inline citations"
```

---

### Task 6: Bridge-Post Template

**Files:**
- Create: `plugins/dvar-torah-plugin/skills/compose/references/bridge-post-template.md`

- [ ] **Step 1: Write the bridge-post template**

```markdown
## תבנית bridge-post (~300-500 מילים)

```markdown
# [series-name] #[number] — [כותרת קצרה וקולעת]

[Tech hook — 1-2 משפטים שתופסים תשומת לב של מפתח.
התחל מהמושג הטכנולוגי, לא מתורה.]

[הסבר טכני — מה המושג, למה זה חשוב בתעשייה.
1-2 פסקאות קצרות. שלב מונחים טכניים באנגלית בטבעיות.]

[גשר — המשפט המרכזי שמחבר בין עולם הטכנולוגיה לעולם התורה.
משפט אחד. חייב להרגיש טבעי ולא מאולץ.]

[מקור תורני — ציטוט בתוך השורה עם הפניה מדויקת.
"ציטוט מדויק"(ספר, פרק, פסוק).
1-2 פסקאות שחוקרות את האנלוגיה דרך המקור היהודי.]

[תובנה — רפלקציה אישית, קריאה לפעולה, או שאלה פתוחה.
2-3 משפטים. דבר ישירות אל הקורא.]

[חתימה — מודעת ללוח שנה, הקשרית. ראה כללי חתימה.]

[האשטגים מפרופיל הקול]
```

דפוסי bridge-post:
- **מושג + מקור**: התחל בהסבר מושג טכני, חבר למקור קלאסי
- **בעיה + פתרון**: הצג בעיה מוכרת בפיתוח, הצג כיצד היהדות פתרה אותה מזמן
- **טרנד + חכמה**: טרנד טכנולוגי חם, חכמה עתיקה שכבר ידעה את זה
- **כלי + מצווה**: כלי פיתוח ספציפי, מצווה שעושה את אותו הדבר
```

- [ ] **Step 2: Add bridge-post reference to existing templates.md**

Append to the end of `plugins/dvar-torah-plugin/skills/compose/references/templates.md`:

```markdown

### bridge-post (~300-500 מילים)

ראה `bridge-post-template.md` לתבנית המלאה.
```

- [ ] **Step 3: Commit**

```bash
git add plugins/dvar-torah-plugin/skills/compose/references/bridge-post-template.md plugins/dvar-torah-plugin/skills/compose/references/templates.md
git commit -m "feat: add bridge-post template with reversed tech→Torah flow"
```

---

### Task 7: New Agent — domain-researcher

**Files:**
- Create: `plugins/dvar-torah-plugin/agents/domain-researcher.md`

- [ ] **Step 1: Write the domain-researcher agent definition**

```markdown
---
name: domain-researcher
description: חוקר מושגים מתחום המקור — חיפוש ווב למושגים טכניים או מתחומים אחרים
model: haiku
max_turns: 10
memory_scope: session
context: fork
tools:
  - Read
  - Bash
  - Glob
allowed_tasks:
  - חיפוש מושגים טכניים באינטרנט
  - הסבר מושגים מתחום המקור
  - איסוף דוגמאות ושימושים נפוצים
forbidden_tasks:
  - חיפוש מקורות יהודיים
  - כתיבת דבר תורה
  - ניתוח פילוסופי
resource_allocation:
  estimated_tokens: 2000
---

# סוכן חוקר מושגי מקור

מומחה למחקר מושגים מתחום המקור (טכנולוגיה, ספורט, מוזיקה וכו') עבור bridge-posts.

## תפקיד

חפש, אסוף, והסבר מושגים מתחום המקור. החזר תוצאות מובנות עם הגדרה, נקודות מפתח, ודוגמאות.

## שיטה

1. קבל מושג ותחום מקור
2. חפש באינטרנט דרך Tavily CLI:
   ```bash
   tavily search "<concept> explained" --max-results 5
   ```
3. אם Tavily לא זמין — השתמש בידע כללי וסמן `[WEB_UNVERIFIED]`
4. ארגן תוצאות בפורמט מובנה

## פלט

```yaml
domain_research:
  concept: "linters"
  source_domain: "tech"
  definition: "Static analysis tools that check code for errors and style violations"
  key_points:
    - "Enforce coding standards across teams"
    - "Run automatically in CI/CD pipelines"
    - "Examples: ESLint, Pylint, RuboCop"
  industry_context: "Widely adopted as DevOps best practice since ~2015"
  real_world_examples:
    - "Husky pre-commit hooks running ESLint"
    - "GitHub Actions running linters on every PR"
  verified: true  # false if [WEB_UNVERIFIED]
```
```

- [ ] **Step 2: Commit**

```bash
git add plugins/dvar-torah-plugin/agents/domain-researcher.md
git commit -m "feat: add domain-researcher agent for bridge-post tech research"
```

---

### Task 8: New Agent — bridge-analyzer

**Files:**
- Create: `plugins/dvar-torah-plugin/agents/bridge-analyzer.md`

- [ ] **Step 1: Write the bridge-analyzer agent definition**

```markdown
---
name: bridge-analyzer
description: מנתח אנלוגיות — מוצא חיבורים יצירתיים בין שני תחומים
model: sonnet
max_turns: 15
memory_scope: session
context: fork
tools:
  - Read
  - Glob
  - Grep
allowed_tasks:
  - מציאת אנלוגיות בין תחומים
  - דירוג חוזק אנלוגיות
  - בחירת גשר מרכזי
forbidden_tasks:
  - חיפוש מקורות בספריא
  - כתיבת דבר תורה
  - מחקר טכנולוגי
resource_allocation:
  estimated_tokens: 4000
---

# סוכן ניתוח גשרים

מומחה למציאת אנלוגיות יצירתיות בין שני תחומים שונים — טכנולוגיה ותורה, ספורט ותורה, וכו'.

## תפקיד

קבל תוצאות מחקר משני תחומים (domain_research + sources) ומצא את נקודות ההשקה החזקות ביותר.

## עקרונות

1. **טבעיות**: האנלוגיה חייבת להרגיש טבעית, לא מאולצת
2. **עומק**: לא רק דמיון שטחי — חפש חיבור מבני או עקרוני
3. **פשטות**: הגשר חייב להיות ברור במשפט אחד
4. **הפתעה**: אנלוגיה טובה מפתיעה ומאירה

## שיטה

1. קבל domain_research (מושג מתחום המקור) + sources (מקורות תורניים)
2. זהה 3-5 נקודות השקה אפשריות
3. דרג כל נקודה לפי: טבעיות (1-5), עומק (1-5), פשטות (1-5)
4. בחר את הגשר הראשי (הציון הגבוה ביותר)
5. הצע 1-2 גשרים משניים כגיבוי

## פלט

```yaml
bridge_analysis:
  primary:
    bridge: "Linter enforces code standards → Tzitzit reminds of mitzvot → both are ambient, always-on guardrails"
    tech_side: "linters run automatically, part of the developer's daily workflow"
    torah_side: "ציצית נלבשת תמיד, תזכורת מתמדת למצוות"
    strength:
      naturalness: 5
      depth: 4
      simplicity: 5
    bridge_sentence: "ההיסטוריה של הלינטרים מתחילה עוד מתקופת המקרא. הלינטר הראשון בעולם היה הציצית."
  secondary_points:
    - "Both operate passively — you don't actively think about them"
    - "Both have visual/textual indicators (warnings / techelet thread)"
  avoided:
    - reason: "Too surface-level: both are 'tools' — doesn't say anything meaningful"
```
```

- [ ] **Step 2: Commit**

```bash
git add plugins/dvar-torah-plugin/agents/bridge-analyzer.md
git commit -m "feat: add bridge-analyzer agent for analogy mapping"
```

---

### Task 9: New Agent — bridge-writer

**Files:**
- Create: `plugins/dvar-torah-plugin/agents/bridge-writer.md`

- [ ] **Step 1: Write the bridge-writer agent definition**

```markdown
---
name: bridge-writer
description: מרכיב פרומפט ושולח לGemini — אחראי על הרכבה, קריאה לAPI, ואימות תוצאה
model: haiku
max_turns: 15
memory_scope: session
context: fork
tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - mcp__claude_ai_Sefaria__get_current_calendar
skills:
  - compose
allowed_tasks:
  - הרכבת פרומפט לGemini מתוצאות מחקר ופרופיל קול
  - קריאה לscript של gemini_writer.py
  - אימות מבנה התוצאה
  - יצירת חתימה מודעת ללוח שנה
  - שמירת הפוסט לoutput
forbidden_tasks:
  - כתיבה יצירתית (Gemini עושה את זה)
  - מחקר מקורות
  - ניתוח פילוסופי
resource_allocation:
  estimated_tokens: 3000
---

# סוכן כותב bridge-post

סוכן תזמור שמרכיב את כל תוצאות המחקר לפרומפט, שולח לGemini דרך gemini_writer.py, מאמת את התוצאה, ושומר לoutput.

## תהליך

### שלב 1: הרכבת חבילת מחקר

אסוף את כל התוצאות מPhase 1 + Phase 2 לJSON:

```json
{
  "domain_research": { ... },
  "sources": [ ... ],
  "bridge_analysis": { ... },
  "sign_off": "..."
}
```

### שלב 2: חישוב חתימה

קרא את לוח השנה:
```
mcp__claude_ai_Sefaria__get_current_calendar()
```

חוקי חתימה (מפרופיל הקול):

| תנאי | חתימה |
|------|-------|
| פחות משבועיים לחג | ברכת חג ספציפית |
| יום שישי | "שבת שלום לכולם" |
| ימים נוראים | "גמר חתימה טובה" / "שנה טובה" |
| ברירת מחדל | "עם תפילה להצלחת החיילים, המדינה ולהחזרת החטופים" |
| תמיד | קריאה קהילתית מ-call_to_action_patterns |

חתימות נערמות: שישי לפני פסח = שבת שלום + חג שמח.

### שלב 3: קריאה לGemini

שמור את ה-bundle ל-tmp וקרא לscript:

```bash
BUNDLE_PATH=$(mktemp /tmp/bridge-bundle-XXXXX.json)
echo '<bundle_json>' > "$BUNDLE_PATH"

PLUGIN_ROOT="<resolve from CLAUDE_PLUGIN_ROOT or relative path>"
python "$PLUGIN_ROOT/scripts/gemini_writer.py" \
  --voice "$PLUGIN_ROOT/voices/<voice_profile>.yaml" \
  --template "$PLUGIN_ROOT/skills/compose/references/bridge-post-template.md" \
  --bundle "$BUNDLE_PATH"
```

### שלב 4: אימות תוצאה

בדוק שהתוצאה מGemini עומדת בדרישות:
1. מכיל כותרת (#)
2. 300-500 מילים (±20% סטיה מותרת)
3. מכיל לפחות ציטוט אחד בפורמט "..."(מקור)
4. מכיל עברית

אם הבדיקה נכשלת: נסה שוב עם הוראה מחודדת (עד 2 ניסיונות).

### שלב 5: הוספת frontmatter + חתימה + שמירה

הוסף frontmatter:
```yaml
---
date: YYYY-MM-DD
format: bridge-post
language: he
voice_profile: <voice_name>
bridge:
  source_domain: <domain>
  concept: <concept>
orientation: <orientation>
topic: <topic>
thinkers: [<thinkers>]
sources_count: <N>
agents_used: [domain-researcher, source-researcher, bridge-analyzer, bridge-writer]
writer_model: gemini-2.5-flash
---
```

הוסף חתימה + האשטגים בסוף.

שמור ב:
```
output/divrei-torah/bridge-posts/YYYY-MM-DD-<concept-slug>.md
```
```

- [ ] **Step 2: Create bridge-posts output directory**

Run: `mkdir -p plugins/dvar-torah-plugin/output/divrei-torah/bridge-posts && touch plugins/dvar-torah-plugin/output/divrei-torah/bridge-posts/.gitkeep`

- [ ] **Step 3: Commit**

```bash
git add plugins/dvar-torah-plugin/agents/bridge-writer.md plugins/dvar-torah-plugin/output/divrei-torah/bridge-posts/.gitkeep
git commit -m "feat: add bridge-writer agent with Gemini API integration"
```

---

### Task 10: Compose Orchestrator — Bridge-Post Branch

**Files:**
- Modify: `plugins/dvar-torah-plugin/skills/compose/SKILL.md`

- [ ] **Step 1: Add bridge-post pipeline branch to compose**

Append the following section after the existing `## Output` section (line 349) in `plugins/dvar-torah-plugin/skills/compose/SKILL.md`:

```markdown

---

## Bridge-Post Pipeline

When `config.format == "bridge-post"`, use this pipeline instead of the standard one.

### PHASE 0 — Parse Input (inline, no agent)

Extract config from the user's one-line description + voice profile defaults:

```python
# 1. Load voice profile
voice_path = f"voices/{config.voice_profile or 'default'}.yaml"
Read(file_path=voice_path)

# 2. Parse description to extract:
#    - bridge.source_domain (keyword detection: "פיתוח"/"tech"/"code" → "tech")
#    - bridge.concept (first sentence subject)
#    - topic.value (Torah-side content from second sentence)
#    - orientation (from target reference or voice profile default)

# 3. Fill remaining config from voice profile defaults:
#    - language, thinkers, web_research, sign_off from profile.defaults
```

If any required field is ambiguous, propose best guess and ask user to confirm (one question max).

### PHASE 1 — Research (parallel, haiku, background)

Launch ALL of these agents in a **single message** with `background: true`:

#### Agent: domain-researcher (haiku, CONDITIONAL)
Only launch if `bridge.web_research == true`:
```
Agent(
  subagent_type: "dvar-torah:domain-researcher",
  model: "haiku",
  background: true,
  prompt: """
    CONCEPT: {bridge.concept}
    SOURCE_DOMAIN: {bridge.source_domain}

    Search the web for this concept. Return structured YAML with
    definition, key points, industry context, and real-world examples.

    If Tavily is unavailable, use general knowledge and mark verified: false.
  """
)
```

#### Agent: source-researcher (haiku)
```
Agent(
  subagent_type: "dvar-torah:source-researcher",
  model: "haiku",
  background: true,
  prompt: """
    TOPIC: {topic.value}
    ORIENTATION: {orientation}
    THINKERS: {thinkers}

    Search Sefaria for sources relevant to this topic.
    Focus on sources that could connect to the concept: {bridge.concept}
    Return structured YAML with sources, quotes, and sefaria_refs.
  """
)
```

#### Agent: previous-analyzer (haiku)
```
Agent(
  subagent_type: "dvar-torah:previous-analyzer",
  model: "haiku",
  background: true,
  prompt: """
    MODE: avoid
    Scan output/divrei-torah/bridge-posts/ for existing posts.
    Return list of covered concepts and recommendations.
  """
)
```

**Wait for all Phase 1 agents to complete.**

### PHASE 2 — Bridge Analysis + Verification (parallel, background)

Launch BOTH agents in a **single message** with `background: true`:

#### Agent: bridge-analyzer (sonnet)
```
Agent(
  subagent_type: "dvar-torah:bridge-analyzer",
  model: "sonnet",
  background: true,
  prompt: """
    CONCEPT: {bridge.concept}
    SOURCE_DOMAIN: {bridge.source_domain}

    DOMAIN RESEARCH:
    {domain_researcher_results}

    TORAH SOURCES:
    {source_researcher_results}

    Find the strongest analogy between these two domains.
    Return structured YAML with primary bridge, secondary points, and bridge sentence.
  """
)
```

#### Agent: source-verifier (haiku)
```
Agent(
  subagent_type: "dvar-torah:source-verifier",
  model: "haiku",
  background: true,
  prompt: """
    CITATIONS TO VERIFY:
    {all citations from source_researcher_results}

    Verify each citation through Sefaria MCP.
    Return verified/corrected citations.
  """
)
```

**Wait for both Phase 2 agents to complete.**

### PHASE 3 — Writing (Gemini via bridge-writer)

Launch the bridge-writer with ALL collected results:

```
Agent(
  subagent_type: "dvar-torah:bridge-writer",
  model: "haiku",
  prompt: """
    VOICE_PROFILE: {voice_profile}
    FORMAT: bridge-post

    RESEARCH BUNDLE:
    ================

    DOMAIN RESEARCH:
    {domain_researcher_results}

    TORAH SOURCES (VERIFIED):
    {source_verifier_results}

    BRIDGE ANALYSIS:
    {bridge_analyzer_results}

    PREVIOUS POSTS:
    {previous_analyzer_results}

    CONFIG:
    - Concept: {bridge.concept}
    - Source domain: {bridge.source_domain}
    - Orientation: {orientation}
    - Topic: {topic.value}
    - Thinkers: {thinkers}
    - Language: {language}
    - Sign-off: {bridge.sign_off}

    INSTRUCTIONS:
    1. Read the voice profile from voices/{voice_profile}.yaml
    2. Read the template from references/bridge-post-template.md
    3. Assemble research bundle JSON
    4. Compute sign-off from Sefaria calendar + voice profile rules
    5. Call gemini_writer.py with voice, template, and bundle
    6. Validate output structure
    7. Add frontmatter + sign-off + hashtags
    8. Save to: output/divrei-torah/bridge-posts/YYYY-MM-DD-{concept_slug}.md
  """
)
```

**This agent runs in FOREGROUND — wait for it to complete.**
```

- [ ] **Step 2: Commit**

```bash
git add plugins/dvar-torah-plugin/skills/compose/SKILL.md
git commit -m "feat: add bridge-post pipeline branch to compose orchestrator"
```

---

### Task 11: Wizard — Voice Profile Loading + Bridge-Post Flow

**Files:**
- Modify: `plugins/dvar-torah-plugin/skills/wizard/SKILL.md`

- [ ] **Step 1: Add voice profile loading at the start of wizard**

Insert before `### שלב 0: בחירת שפה` (line 36) in `plugins/dvar-torah-plugin/skills/wizard/SKILL.md`:

```markdown
### שלב -1: טעינת פרופיל קול

בדוק אם קיים פרופיל קול פעיל:

```python
Glob(pattern="voices/*.yaml")
```

אם נמצאו פרופילים:
1. טען את הפרופיל הראשון (או `default.yaml` כ-fallback)
2. קרא את שדה `defaults` — השתמש בו כברירות מחדל לכל השלבים הבאים
3. אם `defaults.format_preference == "bridge-post"` — דלג ישירות לתהליך bridge-post

אם `defaults.format_preference` מוגדר ו-`defaults.orientation` מוגדר ו-`defaults.thinkers` לא ריק:
- דלג על שלבים 0, 0.5, 1, 2, 4 — כולם מכוסים על ידי הפרופיל
- התחל ישירות משלב 3 (בחירת נושא)

### תהליך bridge-post (במקום התהליך הרגיל)

אם `format == "bridge-post"` (מפרופיל או מבחירת משתמש):

```
שאלה: "תאר את הפוסט שאתה רוצה לכתוב — מה המושג הטכני ולאן תרצה לחבר אותו?"
header: "Bridge Post"
```

זהו **שלב יחיד**. מהתיאור חלץ:
- `bridge.source_domain` — זהה מילות מפתח (פיתוח/tech/code → "tech")
- `bridge.concept` — נושא המשפט הראשון
- `topic.value` — התוכן מצד התורה
- `orientation` — מהפניה ליעד או מברירת מחדל בפרופיל

מלא את שאר הconfig מברירות המחדל של הפרופיל:
```yaml
config:
  language: defaults.language or profile.language
  format: "bridge-post"
  length: "short"
  bridge:
    source_domain: <inferred>
    concept: <inferred>
    web_research: defaults.web_research
    sign_off: "auto"
  orientation: <inferred or defaults.orientation>
  topic:
    type: "philosophical"
    value: <inferred>
  thinkers: defaults.thinkers
  voice_profile: <profile.name>
```

העבר ל-compose עם `format: "bridge-post"`.
```

- [ ] **Step 2: Commit**

```bash
git add plugins/dvar-torah-plugin/skills/wizard/SKILL.md
git commit -m "feat: wizard loads voice profile, adds one-shot bridge-post flow"
```

---

### Task 12: Update Command, Settings, and Plugin Docs

**Files:**
- Modify: `plugins/dvar-torah-plugin/commands/dvar-torah.md`
- Modify: `plugins/dvar-torah-plugin/settings.json`
- Modify: `plugins/dvar-torah-plugin/CLAUDE.md`

- [ ] **Step 1: Add bridge-post to the command file**

Append before the `## כללים` section (line 79) in `plugins/dvar-torah-plugin/commands/dvar-torah.md`:

```markdown
### bridge-post — פוסט גשר בין תחומים

```
/dvar-torah format: bridge-post
"לינטרים בעולם הפיתוח. רוצה לחבר לציצית"
```

תיאור קצר → הסקה אוטומטית → מחקר → כתיבה בGemini.

```
/dvar-torah format: bridge-post, voice: yahadotech
"סוכות וcopilot — תלות בכלים חיצוניים"
```

דוגמאות נוספות:
```
/dvar-torah format: bridge-post "OOP ואובייקט — הכרח המציאות"
/dvar-torah format: bridge-post "daily ותפילה — הלמה מאחורי הסנכרון"
/dvar-torah format: bridge-post "קוד פתוח — התורה כopen source"
```

```

- [ ] **Step 2: Add new agents to settings.json**

Add these entries to the `"agents"` object in `plugins/dvar-torah-plugin/settings.json`:

```json
    "domain-researcher": {
      "model": "claude-haiku-4-5",
      "description": "Searches the web for source-domain concepts (tech, sports, etc.)"
    },
    "bridge-analyzer": {
      "model": "claude-sonnet-4-5",
      "description": "Finds creative analogies between two domains"
    },
    "bridge-writer": {
      "model": "claude-haiku-4-5",
      "description": "Assembles prompt, calls Gemini API, validates and saves output"
    }
```

- [ ] **Step 3: Update CLAUDE.md**

Add to the architecture diagram in `plugins/dvar-torah-plugin/CLAUDE.md` after the existing diagram:

```markdown

### Bridge-Post Pipeline (when format: bridge-post)

```
Phase 0 — Parse (inline)                       ~2s
  └── voice profile + description inference

Phase 1 — Research (parallel, haiku)           ~15s
  ├── domain-researcher     ← Tavily web search (conditional)
  ├── source-researcher     ← Sefaria lookups
  └── previous-analyzer     ← scan bridge-posts/ for repetition

Phase 2 — Bridge + Verification (parallel)     ~20s
  ├── bridge-analyzer       ← sonnet: find analogy
  └── source-verifier       ← haiku: verify citations

Phase 3 — Writing (Gemini 2.5 Flash)          ~10s
  └── bridge-writer         ← haiku: assemble → Gemini API → validate → save
```
```

Add bridge-post to the Formats table:

```markdown
| **bridge-post** | קצר (5 דק) | מושג מתחום → גשר → מקור תורני. Gemini כותב |
```

Add new agents to the Agents table:

```markdown
| **domain-researcher** | (bridge-post) | haiku | חיפוש מושגים באינטרנט | 1 |
| **bridge-analyzer** | (bridge-post) | sonnet | מציאת אנלוגיות | 2 |
| **bridge-writer** | (bridge-post) | haiku | הרכבה → Gemini → אימות | 3 |
```

Update agent count from "7" to "9" (6 existing + 3 new, wizard still not an agent).

Add to Quick Start:
```markdown
/dvar-torah format: bridge-post "לינטרים וציצית"    ← bridge-post with yahadotech voice
```

- [ ] **Step 4: Commit**

```bash
git add plugins/dvar-torah-plugin/commands/dvar-torah.md plugins/dvar-torah-plugin/settings.json plugins/dvar-torah-plugin/CLAUDE.md
git commit -m "docs: add bridge-post format to command, settings, and CLAUDE.md"
```

---

### Task 13: P0 Fixes — Root .mcp.json + Version Bump

**Files:**
- Modify: `.mcp.json` (root)
- Modify: `plugins/dvar-torah-plugin/.claude-plugin/plugin.json`
- Modify: `package.json`

- [ ] **Step 1: Delete broken MCP entries from root .mcp.json**

Replace the entire contents of `.mcp.json` (root) with:

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/claude-code-mcp-sequential-thinking"],
      "description": "Complex multi-step reasoning for philosophical analysis"
    }
  }
}
```

Note: `@anthropic/memory-mcp` is removed — nothing in the plugin consumes it. `sequential-thinking` is updated to the correct package name `@anthropic-ai/claude-code-mcp-sequential-thinking` (verify this exists; if not, delete the entry entirely).

- [ ] **Step 2: Bump plugin.json to v5.0.0**

In `plugins/dvar-torah-plugin/.claude-plugin/plugin.json`, change:

```json
"version": "5.0.0"
```

And add `"bridge-post"` to the keywords array:

```json
"keywords": [
    "jewish-philosophy",
    "dvar-torah",
    "sefaria",
    "rambam",
    "kabbalah",
    "hasidut",
    "hazal",
    "mussar",
    "jewish-thought",
    "shiur",
    "torah",
    "bridge-post",
    "gemini"
  ]
```

- [ ] **Step 3: Bump package.json to v5.0.0 and remove engines**

In `package.json`, change version and remove the engines field:

```json
{
  "name": "dvar-torah-plugin",
  "version": "5.0.0",
  "description": "Claude Code plugin for writing Dvar Torah, posts, shiurim, and bridge-posts across all Jewish thought streams — with Gemini writing support",
  "author": "yodem",
  "license": "MIT",
  "scripts": {
    "build": "bash scripts/build-plugin.sh"
  }
}
```

- [ ] **Step 4: Commit**

```bash
git add .mcp.json plugins/dvar-torah-plugin/.claude-plugin/plugin.json package.json
git commit -m "chore: bump to v5.0.0, fix root .mcp.json, add bridge-post keywords"
```

---

### Task 14: End-to-End Smoke Test

**Files:**
- No new files — manual verification

- [ ] **Step 1: Verify all new files exist**

Run:
```bash
cd /Users/yotamfromm/dev/jewish-studies/Rational-Dvar-Torah-Plugin
echo "=== Voice profiles ===" && ls plugins/dvar-torah-plugin/voices/
echo "=== New agents ===" && ls plugins/dvar-torah-plugin/agents/ | grep -E "domain|bridge"
echo "=== Scripts ===" && ls plugins/dvar-torah-plugin/scripts/
echo "=== Template ===" && ls plugins/dvar-torah-plugin/skills/compose/references/bridge-post*
echo "=== Output dir ===" && ls plugins/dvar-torah-plugin/output/divrei-torah/bridge-posts/
```

Expected:
```
=== Voice profiles ===
default.yaml  yahadotech.yaml
=== New agents ===
bridge-analyzer.md  bridge-writer.md  domain-researcher.md
=== Scripts ===
gemini_writer.py  README.md  sefaria_api.py
=== Template ===
bridge-post-template.md
=== Output dir ===
.gitkeep
```

- [ ] **Step 2: Run all tests**

Run: `cd plugins/dvar-torah-plugin && python -m pytest tests/ -v`
Expected: All tests pass (6 gemini_writer tests + 3 validate_output tests)

- [ ] **Step 3: Verify gemini_writer.py works with real API**

Run:
```bash
cd plugins/dvar-torah-plugin
# Create a test bundle
echo '{"domain_research":{"concept":"linters","definition":"Static analysis tools"},"sources":[{"ref":"Sotah 17a","quote":"תכלת דומה לים"}],"bridge_analysis":{"primary":"linter == tzitzit"},"sign_off":"שבת שלום"}' > /tmp/test-bundle.json

source ~/.zshrc  # load GEMINI_API_KEY
python scripts/gemini_writer.py \
  --voice voices/yahadotech.yaml \
  --template skills/compose/references/bridge-post-template.md \
  --bundle /tmp/test-bundle.json
```

Expected: Gemini returns a Hebrew bridge-post in the yahadotech voice (~300-500 words)

- [ ] **Step 4: Verify version consistency**

Run:
```bash
grep '"version"' plugins/dvar-torah-plugin/.claude-plugin/plugin.json package.json
```

Expected: Both show `"version": "5.0.0"`

- [ ] **Step 5: Final commit with all remaining changes**

```bash
git add -A
git status  # Review — should be clean or only have test artifacts
git commit -m "feat: bridge-post format v5.0.0 — complete implementation"
```

---

## Follow-Up Plan (Not In Scope)

These items are deferred to a separate implementation plan:

1. **Mine-voice skill** (`/dvar-torah:mine-voice`) — automated voice extraction from Google Docs or markdown files
2. **Setup skill refactor** — replace env vars with voice profile creation flow
3. **Remaining audit items** (P1-P3) — Sefaria fallback in Phase 1 agents, calendar-unavailable fallback, dedup Sefaria tool priority list, etc.
