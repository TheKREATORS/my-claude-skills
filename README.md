# My Claude Skills

Auto-generated collection of Claude Code skills for use in Claude Chat, Cowork, and Code.

**Generated:** 2026-03-19 11:28:08
**Total Skills:** 60

## Installation

### Option 1: Install Globally (Recommended)
```bash
npx skills add <TheKREATORS>/my-claude-skills -g
```

### Option 2: Install for Current Project
```bash
npx skills add <TheKREATORS>/my-claude-skills
```

### Option 3: Install Individual Skills
```bash
npx skills add <TheKREATORS>/my-claude-skills@skill-name
```

## Available Skills (60 total)

- **aside** - Answer a quick side question without interrupting or losing context from the current task. Resume work automatically after answering.
- **brainstorm** - "Deprecated - use the superpowers:brainstorming skill instead"
- **build-fix** - No description
- **checkpoint** - No description
- **claw** - Start NanoClaw v2 — ECC's persistent, zero-dependency REPL with model routing, skill hot-load, branching, compaction, export, and metrics.
- **code-review** - No description
- **cpp-build** - Fix C++ build errors, CMake issues, and linker problems incrementally. Invokes the cpp-build-resolver agent for minimal, surgical fixes.
- **cpp-review** - Comprehensive C++ code review for memory safety, modern C++ idioms, concurrency, and security. Invokes the cpp-reviewer agent.
- **cpp-test** - Enforce TDD workflow for C++. Write GoogleTest tests first, then implement. Verify coverage with gcov/lcov.
- **devfleet** - Orchestrate parallel Claude Code agents via Claude DevFleet — plan projects from natural language, dispatch agents in isolated worktrees, monitor progress, and read structured reports.
- **docs** - Look up current documentation for a library or topic via Context7.
- **e2e** - Generate and run end-to-end tests with Playwright. Creates test journeys, runs tests, captures screenshots/videos/traces, and uploads artifacts.
- **eval** - No description
- **evolve** - Analyze instincts and suggest or generate evolved structures
- **execute-plan** - "Deprecated - use the superpowers:executing-plans skill instead"
- **go-build** - Fix Go build errors, go vet warnings, and linter issues incrementally. Invokes the go-build-resolver agent for minimal, surgical fixes.
- **go-review** - Comprehensive Go code review for idiomatic patterns, concurrency safety, error handling, and security. Invokes the go-reviewer agent.
- **go-test** - Enforce TDD workflow for Go. Write table-driven tests first, then implement. Verify 80%+ coverage with go test -cover.
- **gradle-build** - Fix Gradle build errors for Android and KMP projects
- **harness-audit** - No description
- **instinct-export** - Export instincts from project/global scope to a file
- **instinct-import** - Import instincts from file or URL into project/global scope
- **instinct-status** - Show learned instincts (project + global) with confidence
- **kotlin-build** - Fix Kotlin/Gradle build errors, compiler warnings, and dependency issues incrementally. Invokes the kotlin-build-resolver agent for minimal, surgical fixes.
- **kotlin-review** - Comprehensive Kotlin code review for idiomatic patterns, null safety, coroutine safety, and security. Invokes the kotlin-reviewer agent.
- **kotlin-test** - Enforce TDD workflow for Kotlin. Write Kotest tests first, then implement. Verify 80%+ coverage with Kover.
- **learn** - No description
- **learn-eval** - "Extract reusable patterns from the session, self-evaluate quality before saving, and determine the right save location (Global vs Project)."
- **loop-start** - No description
- **loop-status** - No description
- **model-route** - No description
- **multi-backend** - No description
- **multi-execute** - No description
- **multi-frontend** - No description
- **multi-plan** - No description
- **multi-workflow** - No description
- **orchestrate** - Sequential and tmux/worktree orchestration guidance for multi-agent workflows.
- **plan** - Restate requirements, assess risks, and create step-by-step implementation plan. WAIT for user CONFIRM before touching any code.
- **pm2** - No description
- **projects** - List known projects and their instinct statistics
- **promote** - Promote project-scoped instincts to global scope
- **prompt-optimize** - Analyze a draft prompt and output an optimized, ECC-enriched version ready to paste and run. Does NOT execute the task — outputs advisory analysis only.
- **python-review** - Comprehensive Python code review for PEP 8 compliance, type hints, security, and Pythonic idioms. Invokes the python-reviewer agent.
- **quality-gate** - No description
- **refactor-clean** - No description
- **resume-session** - Load the most recent session file from ~/.claude/sessions/ and resume work with full context from where the last session ended.
- **rust-build** - Fix Rust build errors, borrow checker issues, and dependency problems incrementally. Invokes the rust-build-resolver agent for minimal, surgical fixes.
- **rust-review** - Comprehensive Rust code review for ownership, lifetimes, error handling, unsafe usage, and idiomatic patterns. Invokes the rust-reviewer agent.
- **rust-test** - Enforce TDD workflow for Rust. Write tests first, then implement. Verify 80%+ coverage with cargo-llvm-cov.
- **save-session** - Save current session state to a dated file in ~/.claude/sessions/ so work can be resumed in a future session with full context.
- **sessions** - Manage Claude Code session history, aliases, and session metadata.
- **setup-pm** - Configure your preferred package manager (npm/pnpm/yarn/bun)
- **skill-create** - Analyze local git history to extract coding patterns and generate SKILL.md files. Local version of the Skill Creator GitHub App.
- **skill-health** - Show skill portfolio health dashboard with charts and analytics
- **tdd** - Enforce test-driven development workflow. Scaffold interfaces, generate tests FIRST, then implement minimal code to pass. Ensure 80%+ coverage.
- **test-coverage** - No description
- **update-codemaps** - No description
- **update-docs** - No description
- **verify** - No description
- **write-plan** - "Deprecated - use the superpowers:writing-plans skill instead"


## Next Steps

1. **Create GitHub Repo**
   ```bash
   git init
   git add .
   git commit -m "Initial skill export"
   git remote add origin https://github.com/YOUR_USERNAME/my-claude-skills.git
   git push -u origin main
   ```

2. **Update Repository URL**
   Edit `skills.json` and replace `YOUR_USERNAME` with your GitHub username

3. **Install in Claude Environments**
   - **Claude Chat/Cowork**: Use the installation commands above
   - **Claude Code**: Skills already available locally

## Skills Categories

### Code Review & Quality
code-review, cpp-review, cpp-test, go-review, go-test, kotlin-review, kotlin-test, python-review, rust-review, rust-test, test-coverage

### Build & Compilation
build-fix, cpp-build, go-build, gradle-build, kotlin-build, rust-build

### Development Workflow
code-review, execute-plan, multi-execute, multi-plan, plan, update-codemaps, verify, write-plan

### Utilities
aside, brainstorm, checkpoint, claw, devfleet, docs, e2e, eval, evolve, harness-audit, instinct-export, instinct-import, instinct-status, learn-eval, learn, loop-start, loop-status, model-route, multi-backend, multi-frontend, multi-workflow, orchestrate, pm2, projects, promote, prompt-optimize, quality-gate, refactor-clean, resume-session, save-session, sessions, setup-pm, skill-create, skill-health, tdd, update-docs

---

**Generated by:** export-skills.py
**Last Updated:** 2026-03-19T11:28:08.733452
