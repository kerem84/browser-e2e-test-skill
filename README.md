# Browser E2E Test Skill

A Claude Code skill that autonomously tests web pages via Chrome, finds bugs, fixes source code, and re-tests until everything passes.

## The Problem

When you ask Claude Code to test a web page in Chrome, it often asks you to manually verify things instead of doing it itself. This skill eliminates that behavior entirely.

## What It Does

```
You: "browser test: localhost:3000/login, admin/admin ile giris yap, dashboard yuklensin"

Claude: connects to Chrome -> navigates -> fills form -> clicks login
        -> verifies dashboard loaded -> finds console error
        -> reads source code -> fixes the bug -> reloads -> re-tests
        -> all green -> prints report
```

**Key behavior:** Claude never asks "please check" or "can you verify". Every verification is programmatic via Chrome MCP tools.

## How It Works

```
Natural Language Instruction
        |
        v
+------------------+
| Parse Test Steps |  Break instruction into actions
+------------------+
        |
        v
+------------------+
| Execute & Verify |  Run each step + check console/network/DOM
+------------------+
        |
   fail |
        v
+------------------+
|    Fix Loop      |  Classify error -> find source -> fix code -> reload
| (max 3 retries)  |  Same error 3x? -> escalate to user with report
+------------------+
        |
        v
+------------------+
|   Test Report    |  Steps table + fixes applied + health checks
+------------------+
```

## Installation

Copy the skill files to your Claude Code skills directory:

```bash
# Clone this repo
git clone https://github.com/kerem84/browser-e2e-test-skill.git

# Copy to Claude Code skills directory
cp -r browser-e2e-test-skill/* ~/.claude/skills/browser-e2e-test/
```

Or manually create the directory and copy the files:

```
~/.claude/skills/browser-e2e-test/
├── SKILL.md              # Main skill definition
├── test-runner.md        # Core test loop procedure
├── verification.md       # Per-step verification checklist
└── examples/
    └── sample-tests.md   # Example test scenarios
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- [Claude in Chrome](https://chromewebstore.google.com/detail/claude-in-chrome/) extension (MCP bridge)
- Chrome browser running with the extension connected

## Usage

Use any of these trigger phrases in Claude Code:

```
browser test: <your test instruction>
chrome test: <your test instruction>
e2e test: <your test instruction>
tarayicida test et: <your test instruction>
sayfayi test et: <your test instruction>
```

### Examples

**Login flow:**
```
browser test: go to localhost:3000/login, enter admin@test.com / 123456, click login, verify dashboard loads
```

**Link validation:**
```
e2e test: open localhost:5173, click every nav link, verify no 404 pages
```

**Form submission:**
```
chrome test: fill the contact form, click submit, verify success message appears
```

**Turkish:**
```
tarayicida test et: localhost:3000 urun listesi sayfasini ac, filtreleme calissin
```

## Test Report Output

After each run, a structured report is printed to the terminal:

```
============================================
  BROWSER E2E TEST RAPORU
============================================
URL:    http://localhost:3000/login
Tarih:  2026-03-23 14:30
Sonuc:  BASARILI (2. denemede)
============================================

TEST ADIMLARI:
| # | Adim               | Sonuc     | Detay            |
|---|--------------------|-----------|------------------|
| 1 | Navigate /login    | PASS      | Page loaded      |
| 2 | Fill email         | PASS      | Input found      |
| 3 | Fill password      | PASS      | Input found      |
| 4 | Click login        | FAIL>PASS | Fixed on retry   |
| 5 | Verify dashboard   | PASS      | "Welcome" found  |

YAPILAN DUZELTMELER:
| # | Dosya         | Satir | Degisiklik            | Sebep              |
|---|---------------|-------|-----------------------|--------------------|
| 1 | src/Login.tsx | 42    | Added onClick handler | Missing click event|

SAGLIK KONTROLLERI:
- Console Errors: 0
- Network Errors: 0
- Sayfa Yukleme: OK
============================================
```

## Fix Loop

When a test step fails, the skill enters an autonomous fix loop:

1. **Classify** the error (console error, network error, missing element, wrong content)
2. **Locate** the source file using error stack traces or grep
3. **Read** the source code
4. **Fix** with minimal changes (no refactoring, no unrelated edits)
5. **Reload** and re-test the failed step
6. **Repeat** up to 3 times per unique error

If the error persists after 3 attempts, the skill stops and provides a detailed failure report with what was tried and recommended next steps.

## Verification Checklist

Every test step is verified against 6 checks:

| Check | Tool | What It Catches |
|-------|------|-----------------|
| Page loaded | `read_page` | Blank pages, crashes |
| Console errors | `read_console_messages` | JS runtime errors |
| Network errors | `read_network_requests` | 4xx/5xx responses |
| Element exists | `find` | Missing DOM elements |
| Text content | `get_page_text` | Wrong text/state |
| Visual integrity | `screenshot` | Layout breaks |

## Architecture

The skill is prompt-driven (no scripts). It leverages:

- **Claude in Chrome MCP tools** for browser automation (`find`, `read_page`, `navigate`, `form_input`, `computer`, etc.)
- **Claude Code native tools** for source code fixes (`Read`, `Edit`, `Grep`, `Glob`)

This dual capability is the key insight: Claude can both control the browser AND edit source files in the same session.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Entry point. Triggers, behavioral rules, tool set, report format |
| `test-runner.md` | 4-phase test loop: parse, connect, execute, report |
| `verification.md` | 6-point verification checklist run after every step |
| `examples/sample-tests.md` | 3 scenarios: happy path, fix loop, escalation |

## License

MIT
