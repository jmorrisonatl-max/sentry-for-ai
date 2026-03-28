# Test Coverage Analysis

## Current State

This codebase has **zero tests and no test infrastructure**. There are no test files, test frameworks, package managers, or CI steps that run tests. The only CI automation is the Warden code review bot (`.github/workflows/warden.yml`).

While the project is primarily markdown-based (AI agent skills and reference docs), there are many structural invariants, content quality rules, and cross-referencing constraints that are currently only enforced manually via the quality checklist in `skills/sentry-sdk-skill-creator/references/quality-checklist.md`. Automating these checks would catch regressions and maintain consistency as the skill library grows.

## Proposed Test Areas

### 1. YAML Frontmatter Validation (High Priority)

Every `SKILL.md` file must have valid YAML frontmatter with specific fields. Currently nothing enforces this.

**What to test:**
- Frontmatter exists and is parseable YAML (starts with `---`, has closing `---`)
- Required fields present: `name`, `description`
- `name` matches the parent directory name (e.g., `sentry-react-sdk/SKILL.md` must have `name: sentry-react-sdk`)
- `name` is kebab-case, 1-64 characters
- `description` is under 1024 characters, contains no angle brackets
- `license` field is `Apache-2.0` when present
- `allowed-tools` field is valid when present (comma-separated known tool names)

**Files affected:** All 16 `SKILL.md` files

**Implementation:** A simple shell script or Python script using `pyyaml` or even just regex parsing.

---

### 2. Structural Integrity (High Priority)

The project follows a strict directory convention. Tests should enforce the expected structure.

**What to test:**
- Every directory under `skills/` contains a `SKILL.md`
- SDK skill bundles (`sentry-*-sdk`) have a `references/` subdirectory
- Reference files follow the one-topic-per-file convention (file names match known pillars: `error-monitoring.md`, `tracing.md`, `profiling.md`, `logging.md`, `session-replay.md`, `crons.md`, `metrics.md`, `ai-monitoring.md`, `user-feedback.md`, etc.)
- No orphan reference files that aren't dispatched from the parent `SKILL.md`
- No empty files (every `.md` file has meaningful content)

---

### 3. Cross-Reference Validation (High Priority)

Skills reference other skills by name. Broken references would send agents to nonexistent skills.

**What to test:**
- Every skill name mentioned in any `SKILL.md` (pattern: `sentry-[\w-]+`) corresponds to an actual directory under `skills/`
- Cross-link tables in Phase 4 of SDK skills reference real skills
- No circular or self-references that would confuse an agent

**Implementation:** `grep -oP 'sentry-[\w-]+'` across all skill files, then verify each match exists in `skills/`.

---

### 4. MCP Configuration Consistency (Medium Priority)

Two MCP config files must stay in sync: `.mcp.json` (Claude Code) and `mcp.json` (Cursor).

**What to test:**
- Both files are valid JSON
- Both files define the same servers with the same URLs
- Server URLs are reachable (optional, could be a separate integration test)

---

### 5. Code Example Syntax Validation (Medium Priority)

Skills contain embedded code examples in fenced code blocks. Invalid examples waste agent time.

**What to test:**
- Bash code blocks (```` ```bash ````) contain syntactically valid shell commands
- Python code blocks contain parseable Python (`python3 -c "import ast; ast.parse(code)"`)
- JavaScript/TypeScript blocks contain parseable code
- JSON blocks are valid JSON
- No truncated examples with `// ...` or `# ...` placeholders (per quality checklist)

**Implementation:** Extract fenced code blocks, validate syntax per language tag.

---

### 6. Content Quality Checks (Medium Priority)

The quality checklist defines standards that could be automated.

**What to test:**
- No `TODO`, `FIXME`, `XXX`, or `HACK` markers left in any skill file
- SDK skills include all required phases (Phase 1: Detect, Phase 2: Recommend/Install, Phase 3: Guide, Phase 4: Cross-Link)
- Reference files state minimum SDK version near the top
- Reference files include a troubleshooting section
- Config option tables have required columns (option name, type, default, purpose)
- No content before the opening `---` of frontmatter

---

### 7. Consistency Between SKILL.md and Reference Files (Medium Priority)

API names, config options, and version numbers should be consistent across a skill bundle.

**What to test:**
- SDK init function names used in `SKILL.md` match those in reference files
- Config option names (e.g., `tracesSampleRate`, `replaysSessionSampleRate`) are spelled consistently
- Minimum version claims don't conflict between files in the same bundle

---

### 8. warden.toml Validation (Low Priority)

**What to test:**
- Valid TOML syntax
- Required fields present (`version`, `defaults`, `skills`)
- Referenced skill paths match actual file structure

---

### 9. GitHub Workflow Validation (Low Priority)

**What to test:**
- `.github/workflows/warden.yml` is valid YAML
- Required secrets are referenced
- Trigger events are correct

---

## Recommended Implementation Plan

### Phase 1: Bootstrap test infrastructure
- Add a lightweight test runner. Options:
  - **Shell script** (`tests/run.sh`) - zero dependencies, works everywhere
  - **Python + pytest** - more structured, better assertions, still no heavy deps
  - **Node.js + vitest** - if the team prefers JS tooling
- Add a CI workflow (`.github/workflows/test.yml`) that runs on PRs

### Phase 2: Implement high-priority tests (items 1-3)
- Frontmatter validation
- Structural integrity
- Cross-reference validation

### Phase 3: Implement medium-priority tests (items 4-7)
- MCP config consistency
- Code example syntax checking
- Content quality automation
- Cross-file consistency

### Phase 4: Implement low-priority tests (items 8-9)
- Config file validation
- Workflow file validation

## Expected Impact

- **Prevents regressions** when adding new skills or editing existing ones
- **Enforces the quality checklist** automatically instead of relying on manual review
- **Catches broken cross-references** before they reach users
- **Maintains frontmatter correctness** which is critical for both Claude Code and Cursor plugin discovery
- **Reduces review burden** on PRs by automating mechanical checks
