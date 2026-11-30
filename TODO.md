# Document Polishing TODO

> Format: [`common_rules/todo.md`](../common_rules/todo.md)

**Documentation ambiguity detection system tasks**

---

## Active

### Bulky-Clean Architecture - Week 1 (Phase 1)
- [P1] [✓] Exercise 1: Create bulky version of git_workflow.md - Created docs/bulky/ and docs/clean/ directories, copied git_workflow.md to bulky, added @meta block (version, created, last_polished, status) and 7 assertions targeting critical/high issues found by polish.py (rule3_merge_strategy, rule3_merge_authorization, exceptions_direct_commits, exceptions_skip_review, rule1_branch_naming, hotfix_workflow, rule4_accidental_commit) - Used polish.py to find 15 real ambiguities (2 critical, 8 medium, 5 low) to base assertions on `2026-01-10` #bulky-clean #week1 #exercise1
- [P1] [✓] Exercise 2: Build strip_metadata.py script - Created scripts/strip_metadata.py (127 lines) using line-by-line state machine (no regex), distinguishes block metadata (@meta: remove entire block) vs wrapper metadata (@assertion: remove only tags, keep content), validates no leakage + idempotency - **Bug found & fixed**: Initially treated assertions as blocks (removed content), fixed by checking if tag ends with `-->` on same line (wrapper) vs multi-line (block) - Verification: bulky (461 lines) → clean (440 lines) = original (440 lines) ✓ `2026-01-10` #bulky-clean #week1 #exercise2
- [P1] [✓] Exercise 3: Manual question writing (1h) - **PIVOTED APPROACH**: Original git_workflow.md found to be flawed, cannot use as reliable source. New approach: (1) Research agentic AI + git/GitHub best practices from industry sources (2025 docs), (2) Interview user for workflow preferences via AskUserQuestion, (3) Generate questions that test LLM understanding of strict workflow rules, (4) Create corrected git_workflow_v2.md based on research + user preferences, (5) Test questions in 3 scenarios (cold, old doc, new doc) with Gemini + Codex - **Results**: 24 tests (4 questions × 3 scenarios × 2 models), Cold: 1/8 correct (13%), Old doc: 1/8 correct (13%), New doc: 7/8 correct (88%) - Questions successfully caught 15/16 failures in cold/old scenarios, validating bulky-clean architecture approach - **Deliverables**: temp/user_workflow_profile.md, docs/bulky/git_workflow_v2.md (8 assertions), temp/agentic_git_research.md, temp/generated_questions_based_on_workflow.md, temp/full_test_analysis.md (comprehensive 400-line analysis), temp/test_results/ (24 raw responses) `2026-01-11` #bulky-clean #week1 #exercise3
- [P1] [✓] Exercise 4: Authoring guide - Created docs/bulky/BULKY_FORMAT_GUIDE.md (comprehensive 800+ line guide): Format reference (@meta blocks, @assertion wrappers with id/type/priority attributes), assertion writing guidelines (single concept, clear/explicit, testable, contextual), 5 detailed examples (requirement, constraint, sequence, behavior, error), workflow (write bulky → strip → test → iterate → update metadata), best practices (DOs/DON'Ts, common pitfalls), tool-agnostic design rationale (HTML comments work in any editor) - Assertion types: requirement, constraint, behavior, sequence, error - Priority levels: critical/high/medium/low with impact guidance - ID naming convention: section_concept_detail - Covers complete authoring workflow from creation to testing to iteration `2026-01-11` #bulky-clean #week1 #exercise4

### Pipeline Architecture

### Whole-Document Questioning
- [P1] [✓] Implement whole-document questioning pipeline (Step 5) - YAML question sets with expected key points/anti-points, multi-model answer collection, LLM judge evaluation with verdict/coverage/reasoning, integrated into polish.py via `--questions` flag and standalone `test_questions.py` CLI. Report includes verdict table, per-question details with model answers (300 char preview), key point coverage (✓/✗), anti-point violations, judge reasoning, document score, consensus summary. Fixed PAI context leak in Claude CLI (`--setting-sources local`), fixed YAML `document` field to be metadata-only (not file path), added `--question-results` to `generate_report.py` for modular report regeneration. 109 tests passing. - PR #TBD `2026-03-06` #feature #questioning #whole-document

### Judge Key Point Matching
- [P1] [✓] Replace free-text key point matching with stable identifiers — Added deterministic ID generation (sha256-based), judge prompt now includes IDs alongside key point text, matching by ID not text/position. Omitted IDs → "not evaluated" (excluded from score), degradation flag when >50% missing. Anti-points use same scheme. Backward compatible (auto-generates IDs for existing YAML). 3 new tests (reorder, paraphrase, missing). `2026-03-11` #bug #judge #key-point-matching

### Ambiguity Detector False Positives
- [P2] [✓] Add agreement-aware severity to ambiguity detector — New `_determine_shared_ambiguity_severity()` method checks agree=true + 0 key_differences + similarity >= configurable threshold (default 0.85) → LOW severity instead of MEDIUM. Real disagreements unchanged. `high_agreement_threshold` parameter on AmbiguityDetector. 3 new tests (theoretical→LOW, boundary, real disagreement→MEDIUM+). `2026-03-11` #bug #ambiguity-detector #false-positives

### Other Active Tasks
- [P2] [ ] Test remaining context dependency documents (abbreviations, prerequisites, constraints, comprehensive) `2025-12-12` #testing #session-management
- [P3] [ ] Misleading "Session failed for openrouter_*" log line — `SessionManager.init_sessions_parallel` correctly filters non-`cli` model types out of session init (they are stateless), but the surrounding orchestration code (`scripts/src/session_init_step.py:138-145`, `scripts/src/model_interface.py:318-320`) still reports the filtered models as "Session failed" in the user-visible output. They didn't fail; they were intentionally bypassed. Distinguish "skipped (stateless)" from "failed". `2026-05-02` #observability #ux #openai_compat
- [P3] [ ] AC-24 spec defect in OpenRouter Integration PRD — `generate_report.py --judge X` only stores X as a metadata label rendered in the report (`reporting_step.py:113`); no judge query runs in that path. AC-24 as written cannot be satisfied without bolting fake judge-running logic into the reporting stage. On next PRD revision, either drop AC-24 or downgrade to "openrouter_gemma can be passed to generate_report.py --judge without breaking the report metadata field." `2026-05-02` #spec #docs

## Backlog

### Code Quality (`docs/code_quality_proposal.md`, 2026-11-30)
The proposal's "TODO-ready items" list splits each point below into cards, with the exact files and commands. An edit to watched config (`[tool.*]`, `quality-gate.yaml`, `requirements_test.txt`, `suppressions.txt`, `file_lengths.txt`) needs a PRD that names it, or it is made by hand.
- [P1] [ ] Bootstrap the quality gate by hand: exact pins in requirements_test.txt, pytest pythonpath, delete 9 dead noqa, suppressions and file-length checks under tools/, quality-gate.yaml with diff-cover on scripts/src (proposal items 1–5, blocks A, B, F, I) `2026-11-30` #quality #delivery-boy
- [P1] [ ] Dead-code sweep: dead DocumentPolisher methods, 20 unreferenced scripts/src symbols, list_sessions/build_section_prompt, strategy_name and Interpretation.raw_response, settings.output_dir (block D) `2026-11-30` #refactor #dead-code
- [P1] [ ] Check whether `codex exec resume <id>` and `gemini --resume <id>` work, then pass session_id through or record why not (block C, S5) `2026-11-30` #bug #sessions
- [P1] [ ] Log the judge model after the --judge override so polish.log names the judge actually used (T2) `2026-11-30` #bug
- [P1] [ ] Add encoding="utf-8" to the 33 text-mode open() calls and enable PLW1514 via explicit preview rules (block J) `2026-11-30` #bug #quality
- [P2] [ ] Fix the 28 pyright warnings, then measure and move to standard mode over scripts+tests (block G) `2026-11-30` #quality #types
- [P2] [ ] Convert tests/test_session_management.py to pytest asserts and add the test-asserts check (block I) `2026-11-30` #tests #quality
- [P2] [ ] Enable ruff C901/PLR0911-0915/ARG for scripts with remaining hits allowlisted, after the resume check (block C) `2026-11-30` #quality
- [P2] [ ] Add a judge-failure test, then split DocumentPolisher.polish into one method per step as a pure move (T2) `2026-11-30` #refactor
- [P2] [ ] Smoke-test each entry script's main() with stub models, then widen diff-cover to all of scripts (block I) `2026-11-30` #tests #quality
- [P2] [ ] Move the CLI subprocess call into cli_runner.run_cli as a pure move, then ban subprocess elsewhere via TID251 (T4a) `2026-11-30` #refactor #duplication
- [P2] [ ] Behaviour change: stop model_interface.py:297 swallowing every model-construction failure, with a test (T4c) `2026-11-30` #bug
- [P2] [ ] Golden-file test for ReportingStep.generate_report with the date frozen, then split it into per-block helpers as a pure move (T3) `2026-11-30` #refactor #reporting
- [P2] [ ] Split load_question_set_from_dict into field, question and point-id helpers before the questioning rework (T5) `2026-11-30` #refactor #questioning
- [P2] [ ] Add Ambiguity.from_dict and use it in detection_step and reporting_step (T6) `2026-11-30` #refactor #duplication
- [P3] [ ] Merge the three severity emoji maps into one constant, reviewing the golden-file diff (T3) `2026-11-30` #refactor #reporting
- [P3] [ ] Move shared entry-script loading into scripts/cli_common.py, then gate jscpd on scripts with --format python (T7, block E) `2026-11-30` #refactor #duplication #quality
- [P3] [ ] Measure per-module pyright strict counts and add the modules at 0 to a strict list (block G) `2026-11-30` #types
- [P3] [ ] After the refactor cards, shrink suppressions.txt and file_lengths.txt, naming each removed entry in the PRD `2026-11-30` #quality

### Bulky-Clean Architecture - Week 2-3 (Future)
- [P2] [ ] Week 2: Question template implementation - Implement question templates for all assertion types (requirement, constraint, sequence, behavior, error), create template engine to generate questions from @assertion markers, test templates with real assertions from git_workflow.md, measure question quality (leakage, answerability, coverage) `#bulky-clean #week2 #templates
- [P2] [ ] Week 3: Integration & validation - Wire up template engine to questioning_step.py, create validate_bulky.py script to check bulky doc format, test full pipeline (bulky → questions → LLM testing → detection), compare results with manual polish.py run, create guidelines for when to use bulky-clean vs direct polish `#bulky-clean #week3 #integration

### Question-Based Testing
- [P2] [ ] Rework questioning step based on expert reviews - Redesign templates using @assertion markers (see docs/question_testing/), implement hybrid approach (templates 80% + LLM 20%), extend document_structure.md for testability, add Phase 3-5 tests `2025-12-29` #question-testing #rework #expert-feedback

### Documentation Quality
- [P1] [ ] Fix git_workflow.md errors - Document found to contain factual errors during Exercise 3 (e.g., Question 2 asks "When can you commit directly to main?" with answer "Only on initial repository setup" but this doesn't match the exceptions_skip_review assertion which is about PR review, not direct commits) - Review and correct all sections based on agentic AI research (temp/agentic_git_research.md) - Align with user's strict workflow: user-only merge, never skip review, always PR for hotfixes, rebase+squash default `2026-01-10` #docs #correctness #git-workflow

### Usability
- [P2] [ ] Clarify polish.py execution directory in documentation - Add clear instructions on where to run polish.py from (scripts/ vs project root), auto-detect config.yaml location, or provide better error message with example `2026-01-10` #docs #usability #ux

### Project Standards
- [P2] [ ] Enforce temp file location rule - Add check that temp files use project temp/ directory, not system /tmp/. Update AGENTS.md or project_practices.md with rule. Add validation to strip_metadata.py tests `2026-01-10` #standards #cleanup

### Increment 2 - Other Polish Tasks
- [P2] [ ] Add adversarial/red-team prompt variant for interpretation testing `2025-12-01` #improvement #gemini-feedback
- [P2] [ ] Profile `iterations` field is dead config — `scripts/config.yaml` defines `iterations: 1/2/3` for `quick`/`standard`/`thorough` profiles, but neither `polish.py` nor anything under `scripts/src/` reads it. Verified via `grep -rn iteration scripts/`. Profiles functionally differ only by their `models` list; every run is single-pass regardless of profile. Either (a) implement actual multi-iteration polishing (run testing + detection N times and aggregate), or (b) remove the dead field from `config.yaml` and any docs that mention it to avoid misleading users. Discovered while polishing the team-coordinator skill draft. `2026-05-01` #bug #cli #usability

### Edge Cases (Return if issues recur)
- [P3] [ ] Handle models asking for clarification instead of following prompt format (e.g., section_20 in document_structure test - Claude responded with "I need to clarify the context here" instead of JSON) `2025-12-26` #edge-case #prompt-compliance
- [P3] [ ] Fix Gemini JSON parsing failure (section_7 in todo.md test - looks like valid JSON but failed to parse) `2025-12-26` #edge-case #gemini #parsing
- [P3] [ ] Investigate Gemini timeout issues (increase timeout or simplify prompts) `2025-12-26` #edge-case #gemini

### Purpose Prompt Presets
- [P3] [ ] Add purpose-based prompt presets — allow configuring polish prompt per document type (legal, technical, narrative, git-workflow) without per-run config. Makes tool adaptable to different audiences and writing styles. `2026-03-08` #feature #ux #prompting

### Increment 3 - Fix Generation
- [P2] [ ] Implement `fix_generator.py` with real fix strategies `2025-12-01` #increment3
  - 🚫 Blocked — flaw detection quality must be reliable first (D2 agreement-aware severity unresolved)
- [P2] [ ] Implement `fix_applier.py` to modify documents `2025-12-01` #increment3
- [P2] [ ] Add iteration support (re-test after fixes) `2025-12-01` #increment3
- [P2] [ ] Implement agreement scoring (% of models that agree) `2025-12-01` #increment3
- [P2] [ ] Use model-reported ambiguities as input to fix generator `2025-12-06` #increment3 #leverage-data

### Increment 4 - Polish & Package
- [P3] [ ] Add FastEmbed strategy as optional optimization `2025-12-01` #optimization #optional
- [P3] [ ] Implement hybrid strategy (embeddings filter → LLM verify) `2025-12-01` #optimization
- [P3] [ ] Add readability scoring to prevent robotic writing `2025-12-01` #quality #gemini-feedback
- [P3] [ ] Create setup.py / pyproject.toml `2025-12-01` #packaging
- [P3] [ ] Create proper README.md with usage instructions `2025-12-01` #docs
- [P3] [ ] Add .env.example for API keys `2025-12-01` #packaging

## Completed

- [P3] [✓] API model support (OpenAI, Anthropic direct) — Delivered as `type: openai_compat` HTTP transport (provider-agnostic OpenAI Chat Completions client). Same class serves OpenRouter, OpenAI direct, Together, Groq, Ollama, vLLM, Azure OpenAI, etc. via per-instance `base_url` + `api_key_env` + `model_id` config. Three `openrouter_*` example entries in `config.yaml` (gemma free, qwen free, gpt-oss paid). `2026-05-02` #feature #openai_compat
- [P1] [✓] Intermediate result saving with --resume flag - `TestingStep.test_sections` now saves `test_results_partial.json` after each section using os.fsync for durability. On crash, re-running with `--resume` skips already-completed sections. Partial file cleaned up on successful completion. Corrupt partial handled gracefully. Added `--resume` CLI flag to polish.py. 5 new tests in test_intermediate_saves.py (132 total). - PR #33 `2026-02-25` #feature #resilience #crash-recovery
- [P1] [✓] Fix half-step numbering across entire pipeline - Renumbered steps from 1/1.5/2/3/4 to sequential 1/2/3/4/5 across scripts/polish.py, session_init_step.py, testing_step.py, detection_step.py, reporting_step.py. No functional changes, pure string/docstring updates. All 132 tests passing. - PR #32 `2026-02-25` #architecture #refactor #clarity
- [P1] [✓] Implement Question-Based Testing Framework (Phase 1 & 2) - Created questioning_step.py (~1,000 LOC: 6 dataclasses, ElementExtractor with 8 regex patterns, TemplateApplicator with 14 templates, QuestionValidator with 4 rules, coverage calculation), question_templates.json (14 templates across 5 categories), generate_questions.py CLI (~300 LOC: generate/validate/coverage commands), test_questioning_step.py (47 tests, 85% coverage) - Generates targeted questions with 70% section coverage, 60% element coverage targets - Template-based generation (no LLM calls, deterministic) - Fixed 2 Codex review bugs (element coverage counting, short answer leakage detection) - All 127 tests passing (80 original + 47 new) - PR #26 `2025-12-28` #question-testing #phase1 #phase2 #feature
- [P3] [✓] Review shared ambiguity severity calculation: should it use total participating models or only models that noted ambiguities? (Currently uses total participating models) - Confirmed current implementation is correct - Total model count represents sample size for consensus `2025-12-28` #improvement #edge-case
- [P2] [✓] Flag sections where models agree but both noted same ambiguity - Implemented shared ambiguity detection using LLM judge semantic understanding (not keyword matching) - Updated judge prompt to ask about shared concerns, added shared_ambiguities/shared_concerns fields to response, added third detection condition - Severity: MEDIUM for ≥3 models, LOW otherwise - Created 7 comprehensive tests - All 80 tests passing (73 original + 7 new) - 41 lines added to production code - Codex review: Approved with minor suggestions - PR #TBD `2025-12-28` #improvement #edge-case #llm-judge
- [P2] [✓] Modular Architecture Implementation - Created 5 step modules (extraction_step.py, session_init_step.py, testing_step.py, detection_step.py, reporting_step.py ~1,200 LOC), 5 CLI scripts (extract_sections.py, test_sections.py, detect_ambiguities.py, generate_report.py, init_sessions.py), refactored polish.py to use modules (~200 lines moved), created TEST_MODULAR_ARCHITECTURE.md - Enables debug workflows (re-run detection without model queries), iterative development (modify prompts, re-test), prepares for Increment 3 - All 73 tests passing, full backward compatibility maintained - New artifacts: sections.json, session_metadata.json - PR #22 `2025-12-27` #architecture #modularity #refactoring
- [P0] [✓] Fix critical gitignore failures discovered during PR #20 - **Root cause: Inline comments in .gitignore treated as literal pattern** - Pattern `SESSION_LOG.md      # comment` matched file "SESSION_LOG.md      # comment" (with spaces+comment), not actual file "SESSION_LOG.md" - In .gitignore, `#` only starts comment at line beginning, mid-line `#` is literal - **Fix: Moved all inline comments to separate lines** - All 4 issues traced to same root cause: (1) SESSION_LOG.md pattern had trailing spaces+comment, (2) workspace/** pattern had trailing spaces+comment, (3) CI was actually working correctly (patterns genuinely broken), (4) PyCharm correctly showed as non-ignored - **Investigation: Dual analysis (Claude Explore agent + Codex CLI)** independently confirmed same root cause - **Verification: All patterns now work** - git check-ignore returns exit 0, patterns match correctly, files properly ignored - PR #21 `2025-12-26` #critical #gitignore #investigation
- [P1] [✓] Include original document in workspace - Added shutil.copy2() to copy original document to workspace as `original_{filename}` for easy reference - Added logging and display in summary output - All 73 tests passing `2025-12-26` #ux #workspace
- [P2] [✓] Remove "Detailed Test Results" section from report.md - Removed expandable details section with raw model responses - Replaced with simple note pointing to test_results.json - Reduces context waste (reports mainly read by AI models), removes duplication - All 73 tests passing `2025-12-26` #optimization #context-efficiency
- [P3] [✓] Simplify test matrix to Python 3.11 only - Removed multi-version testing (3.8-3.11) for 4x faster CI - This is a personal tool, no need for broad version compatibility - PR #14 `2025-12-13` #ci #optimization
- [P2] [✓] Fix gitignore patterns for workspace/temp/output - Changed patterns from workspace/ to **/workspace/ to match directories anywhere in tree - Fixed issue where scripts/workspace/ was not being ignored - PR #15 `2025-12-13` #bug #gitignore
- [P2] [✓] Add mandatory git workflow check to CLAUDE.md - Added requirement to read common_rules/git_workflow.md before any git command - Added critical note to git_workflow.md header - Prevents future git mistakes `2025-12-13` #process #git
- [P0] [✓] Add GitHub Actions check to prevent gitignore violations - Created .github/workflows/check-gitignore.yml with two-stage validation (gitignore patterns + sensitive files) - Checks files with --diff-filter=ACMRT, uses git check-ignore for validation - Fails CI if gitignored files detected, warns on sensitive patterns - Will prevent future violations like PR #11 `2025-12-13` #critical #ci #github-actions #prevention
- [P0] [✓] Fix fail-fast violation when judge fails - Implemented JudgeFailureError exception, stops immediately on judge failure instead of continuing with false ambiguities - Added comprehensive error handling in polish.py and ambiguity_detector.py - Created 12 new tests (all 73 tests passing) - System now exits cleanly with clear error message when judge times out or returns invalid response `2025-12-13` #bug #critical #fail-fast #judge
- [P1] [✓] Fix Gemini session creation to use "latest" instead of parsing session list `2025-12-12` #bug #gemini #session-management
- [P0] [✓] Implement and test session management for document context `2025-12-12` #feature #session-management #context
- [P1] [✓] Fix chunking logic to handle markdown code fences correctly `2025-12-11` #bug #chunking #data-quality
- [P1] [✓] Filter out faulty/empty interpretations before sending to judge `2025-12-10` #bug #judge #data-quality
- [P1] [✓] Include model-reported ambiguities in judge prompt `2025-12-10` #improvement #judge #data-quality
- [P1] [✓] Add GitHub Actions CI workflow for automated testing `2025-12-10` #devops #ci #testing
- [P1] [✓] Fix LLM-as-Judge response parsing (handle already-parsed JSON format) `2025-12-06` #bug #increment2 #parsing
- [P1] [✓] Test Increment 2 with real documentation (common_rules/todo.md - found 0 ambiguities) `2025-12-06` #testing #increment2
- [P1] [✓] Fix JSON parsing for Claude/Gemini markdown-wrapped responses `2025-12-06` #bug #parsing
- [P1] [✓] Remove default config fallback (fail fast if config not found) `2025-12-06` #refactor #explicit-config
- [P1] [✓] Add progress logging to workspace directory `2025-12-06` #ux #logging
- [P1] [✓] Increment 1 - Core system working `2025-11-30` #increment1
- [P1] [✓] Cleanup temp files and remove outdated/unused files `2025-11-30` #cleanup
- [P1] [✓] Reorganize project structure `2025-11-30` #refactor
- [P1] [✓] Test Increment 1 with real CLI tools `2025-12-01` #testing #increment1
- [P1] [✓] Create `ambiguity_detector.py` module with pluggable strategies `2025-12-01` #increment2
- [P1] [✓] Research sentence embeddings options (Gemini) `2025-12-01` #research
- [P1] [✓] Integrate `ambiguity_detector.py` into `polish.py` `2025-12-01` #increment2 #integration
- [P1] [✓] Wire up LLM-as-Judge strategy (claude as judge) `2025-12-01` #increment2 #core
- [P1] [✓] Add document name to output folder `2025-12-01` #ux #quick-win

## Blocked

- [P1] [✗] Keep or delete QuestioningResult.to_ambiguities and Ambiguity.suggested_fix. If they stay, they go in a watched vulture whitelist, and vulture at 60 joins the gate once this is decided. Waiting on Nik's decision (`docs/code_quality_proposal.md` block D) `2026-11-30` #dead-code #quality #blocked
- [P2] [✗] Send the JSON-only _GUARD with session-mode prompts. Waiting on Nik's decision (proposal T4b) `2026-11-30` #bug #sessions #blocked
- [P2] [✗] `iterations`: (a) implement or (b) remove. If (b), also update AGENTS.md:111-114. Waiting on Nik's decision; the proposal recommends (b). This is the same item as the Backlog "Profile `iterations` field is dead config" entry `2026-11-30` #config #blocked

## Someday/Maybe

- [P3] [ ] Parallel model queues (process all chunks per model independently to avoid blocking on slow models) `#optimization #performance`
- [P3] [ ] "Realistic reading" test mode - feed whole document, test what model actually follows vs skips `#research #future-tool`
- [P3] [ ] Document real-world use cases and examples `#docs`
- [P3] [ ] Create demo video/walkthrough `#docs #marketing`
- [P3] [ ] Add "When NOT to use this tool" section to docs `#docs #gemini-feedback`
- [P3] [ ] Web UI for reports `#feature`

---
