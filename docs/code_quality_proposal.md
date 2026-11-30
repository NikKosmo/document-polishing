# document_polishing: code-quality proposal

Written 2026-11-30, for Nik. This is analysis only: no code was changed.

**Measured at** `9c99b8546559a1bc02429a5ef088f73dcd929f6a` (`9c99b85`, 2026-05-02, HEAD of `main`), with a clean working tree. Paths are relative to this repo; `../<repo>/…` points to a sibling repo. Tool versions are delivery-boy's: ruff 0.17.5, vulture 2.16 and jscpd 5.4.3. pyright is this repo's own `.venv` copy, 1.1.409.

## The short version

- **The repo is small and in fair shape.** No file is over 1,000 lines. Pyright finds 0 errors at the repo's own settings, and there are only 10 suppression comments, 9 of which do nothing. The real debt sits in four places:
  - **Dead code.** 33 vulture findings. About 120 lines of `polish.py` duplicate `reporting_step.py` and are never called.
  - **Two copies of the CLI-calling code.** One safety fix already landed in only one of them (block J).
  - **One unittest-style test file.** delivery-boy's test-assert check would reject it.
  - **Unpinned check tools.**
- **It is about to become active,** so the ratchets pay for themselves. By commit count the most-changed files are `polish.py` (13), then `model_interface.py` and `ambiguity_detector.py` (9 each). `questioning_step.py` and `reporting_step.py` have 6 each, and the planned questioning rework lands in them.
- **Bootstrapping order:**
  1. Pin the tools.
  2. Add a `quality-gate.yaml` that mirrors today's CI plus a few cheap checks, so delivery-boy can build cards for this repo at all (`../delivery-boy/src/delivery_boy/sequence.py:58-60`). These first five TODO items are your hand edits.
  3. Make each later sweep the card that turns its own check on, with the config edit quoted in its PRD (see the rule above the TODO list).
- **Three choices are yours** before some items can run: see "Open decisions for Nik".

## Facts the decisions rest on

**Layout and scope.** There is no package. `scripts/src/` holds 14 flat modules, 4,098 lines. They import each other as top-level names (`from ambiguity_detector import …`) because each entry script does `sys.path.insert(0, …/src)`. The 9 entry scripts in `scripts/*.py` hold 1,562 lines. Tests: 10 files, 3,021 lines, 128 test functions.
- *Line counts:* lines matching `^` per `*.py` under `scripts/` and `tests/`. This equals `wc -l` for files that end in a newline.
- *Test functions:* search for `def test_` in `tests/`.

**Decision: the src-only guards cover all of `scripts/**/*.py`.** That is `scripts/src/` plus the entry scripts. Two consequences:
- **Do not copy delivery-boy's `"scripts/**"` per-file-ignores.** In this repo `scripts/` *is* the product. That exemption would switch every guard off.
- **Put the gate's own helper scripts in a new `tools/`,** not in `scripts/`.

The one temporary exception is diff-cover, which starts at `scripts/src` (block I).

Why the entry scripts are in scope:
- `scripts/polish.py` is the most-changed file in the repo.
- It holds the worst complexity hit, 3 of the 4 confirmed-dead methods and 4 of the 11 clones.
- Covering `scripts/src/` alone would miss all of that.

**Churn.** There have been no commits in the last 180 days: the last one is 2026-05-02, 212 days before this was written. So the all-time history below stands in for "where change will land". Of the 25 commits touching `scripts/` or `tests/`, 24 change `.py` files. Commits per file (`git log --format=@%h --numstat -- scripts tests`):

| File | Lines | Commits | Notes |
|---|---|---|---|
| `scripts/polish.py` | 534 | 13 | orchestrator; every feature touches it |
| `scripts/src/model_interface.py` | 399 | 9 | CLI + HTTP model calls |
| `scripts/src/ambiguity_detector.py` | 686 | 9 | judge logic |
| `scripts/src/questioning_step.py` | 756 | 6 | largest file; target of the questioning rework |
| `scripts/src/reporting_step.py` | 409 | 6 | report rendering; **no direct test** (only stubbed in `tests/test_questioning_step.py:267-281`) |
| `scripts/src/testing_step.py` | 243 | 5 | |
| `scripts/src/session_handlers.py` | 321 | 4 | second copy of CLI calling |

One hygiene commit (`0a109c8`) adds 1 to every file's count. Function by function (`git log -L`):

| Function | Commits | Notes |
|---|---|---|
| `polish()` | 11 | |
| `CLIModel.query` | 7 | includes both safety fixes, `25c6d66` and `90e0972` |
| `generate_report` + comprehension section | 5 | |
| `load_question_set_from_dict` | 5 | |

**Pyright "54 errors" is mostly noise.** That figure comes from an earlier measurement (2026-11-14) that ran pyright over `include: ["."]`. The entry scripts' `sys.path` imports do not resolve that way: it counted 41 unresolved imports. The repo's own config (`include = ["scripts/src"]`) gives a different picture.
- `.venv/bin/pyright -p .` → **0 errors, 28 warnings**. They are warnings only because `pyproject.toml` downgrades three rules to `warning`.
- The 28 are:
  - 16 implicit-Optional defaults (`x: str = None`);
  - 6 calls that pass `None` to `_run_command(input_text: str)` (`scripts/src/session_handlers.py:149,172,205,221,253,285`);
  - 3 that pass `str | None` as `purpose` (`scripts/src/session_manager.py:77,114,198`);
  - 1 closure-narrowing case (`scripts/src/detection_step.py:189`);
  - 2 attribute warnings: `_current_section_id` is assigned on strategy classes that do not declare it (`scripts/src/ambiguity_detector.py:535`).
- The strict count is 868 (earlier measurement, same commit). It includes the unresolved-import cascade, so treat it as an upper bound.

## Check-by-check decisions

### A. Exact-pinned tools + `quality-gate.yaml`: **gate now**
- **Today:**
  - `requirements.txt` mixes runtime deps with `pytest>=7.0`, `ruff>=0.4.0` and `pyright>=1.1.0`. CI installs only that file (`.github/workflows/lint.yml:25`, `.github/workflows/test.yml:25`).
  - There is no `requirements_test.txt` and no `quality-gate.yaml`.
  - The local venv already runs pyright 1.1.409, while CI would take whatever is newest. The same unpinned spec gives different results on different machines.
- **Do:**
  - **New `requirements_test.txt`,** with the versions copied from `../delivery-boy/requirements_test.txt`: pytest==8.3.4, pytest-cov==7.0.0, diff-cover==11.0.2, ruff==0.17.5, pyright==1.1.414, vulture==2.16, jscpd==5.4.3.
  - **Remove the three tools from `requirements.txt`.**
  - **Both CI workflows install both files.**
  - **Add `quality-gate.yaml`.** Its checks are today's CI steps (tests, `ruff check`, `ruff format --check`, pyright), plus suppressions (B), file lengths (F), the four PT rules and diff-cover (I). Add the watch list modelled on kassenbot/delivery-boy, with its script entries pointing at this repo's `tools/check_*.py`. Each later item appends its own check.
- **These are hand edits.** delivery-boy needs a valid gate file before any card can run, so TODO items 1–5 are yours to make.
- **Risk:** low. A pyright bump from 1.1.409 to 1.1.414 could add findings, so run the gate once to confirm.

### B. Suppression allowlist: **gate now** (scope `scripts/`, `tests/`)
- **Today:** 10 comments (search for `noqa|type: ignore|pyright:|pragma: no cover|fmt:` in `*.py`):
  - 7 × `# noqa: E402`, in `tests/test_openai_compat_model.py:23-25` and `tests/test_questioning_step.py:15-18`;
  - 2 × `# noqa: BLE001`, in `scripts/test_questions.py:52,92`;
  - 1 × `# pragma: no cover`, in `scripts/src/model_interface.py:198`.
- **9 of the 10 already suppress nothing.** `pyproject.toml:21` ignores E402 repo-wide, and BLE is not in `select` (`pyproject.toml:11-17`).
- **Do:**
  - Delete the 9 dead `noqa` comments first.
  - Copy `../kassenbot/scripts/check_suppressions.py` to `tools/`, changing only `SCANNED_DIRS` (line 26) to `("scripts", "tests")`.
  - Write `suppressions.txt` with 1 entry (the `pragma: no cover`). Block C adds more when its rules are turned on.

### C. Ruff complexity (C901, PLR0911/0912/0913/0915) + ARG: **gate with a ratchet, after the dead-code sweep and the resume check**
- **Complexity: 16 hits.** `ruff check --isolated --select C901,PLR0911,PLR0912,PLR0913,PLR0915 --output-format concise scripts`. Deleting dead `polish.py::_generate_report` (block D) removes one, leaving 15. The rest are refactor targets T1–T6 below.
- **ARG: 3 hits under `scripts/`.** `ruff check --isolated --select ARG,BLE001,DTZ --output-format concise scripts`.
  - `scripts/src/questioning_step.py:736`: `question` is unused in `_build_issue_description`. Drop the parameter.
  - `scripts/src/session_handlers.py:213,276`: `session_id` is unused in the Gemini and Codex `query_session`. **This may be a bug, so do not allowlist it yet.** Codex `create_session` extracts the real session id (`session_handlers.py:259-262`), then `query_session` ignores it and runs `resume --last` (`:283`). Nothing shown so far proves that either CLI cannot resume by id.
  - **Check first:** do current `codex exec resume <id>` and `gemini --resume <id>` work? If yes, pass `session_id` through and the ARG hits disappear. If no, record the evidence and then decide on the `noqa: ARG002` lines.
- The repo-wide ARG count is 84, nearly all mock and fixture arguments in `tests/` (`--statistics` over the repo root). Keep `tests/**` exempt from ARG and the complexity codes, as kassenbot does.
- **Why a ratchet, not a sweep:** the code is about to change, and T3 needs a characterisation test before it can be split safely. So:
  - Turn the rules on with the 15 remaining complexity hits allowlisted.
  - A refactor card removes the `noqa` comments it makes unnecessary but **leaves the `suppressions.txt` entries in place**. The check reports the slack.
  - A separate, explicitly specified card shrinks the lists.
  - New code starts clean.

### D. Vulture at 60: **sweep, then gate** (whitelist only if you keep the two planned hooks)
- **Today:** 33 findings (`vulture scripts --min-confidence 60`). Each name was searched for across `scripts/` and `tests/` (`.py` and `.yaml`):
  - **Never referenced (24):**
    - in `polish.py`: `_create_ambiguity_detector`, `_generate_report`, `_create_polished_version`;
    - in `ambiguity_detector.py`: `detect_ambiguities_simple` and `Interpretation._try_parse_json`;
    - one function each in other modules: `detection_step.detect_ambiguities_in_results`, `extraction_step.extract_sections_from_document`, `session_init_step.initialize_model_sessions`;
    - in `document_processor.py`: `get_section_by_index`, `count_sections`, `extract_ambiguous_patterns`;
    - in `prompt_generator.py`: `create_implementation_prompt`, `create_qa_prompt`, `create_simple_prompt`, and `PromptTemplates` with its 3 constants;
    - `QuestioningResult.to_ambiguities` (**a planned hook, see below**);
    - `ReportingResult` with `save_report`, `save_polished` and `ambiguities_found`;
    - `SessionManager.get_session_id`.
  - **Used only by tests (2):** `SessionManager.list_sessions` and `build_section_prompt`. Delete them with their tests at `tests/test_session_management.py:447-463`.
  - **Assigned but never read (5):** `AmbiguityDetector.strategy_name`, Gemini `_session_num`, Codex `_session_id` (×3). **Hold the Gemini and Codex ones** until the resume check in block C is done, because they may be what that fix needs.
  - **Dataclass fields that are never read or serialised (2):** `Interpretation.raw_response` and `Ambiguity.suggested_fix` (**a planned hook, see below**).
- **Two of these are planned hooks, not plain dead code:**
  - `QuestioningResult.to_ambiguities` (`scripts/src/questioning_step.py:232`) is the designed merge point that feeds question findings into ambiguities (`docs/question_testing/FRAMEWORK.md:1292,1376`). The questioning rework may need it.
  - `Ambiguity.suggested_fix` is a placeholder for the blocked Increment 3 fix generator (`TODO.md:64`).
  - **Your call:** keep them or delete them. If you keep them, they go in a vulture whitelist file, which is watched config.
- **Removing `raw_response` is not free.** These constructor calls must change with it:
  - `tests/test_shared_ambiguity_detection.py:36,44,74,82,110,113`;
  - `tests/test_judge_fail_fast.py:29`;
  - `tests/test_judge_prompt_content.py:18`;
  - `scripts/src/detection_step.py:98`, `questioning_step.py:255`, `reporting_step.py:370`, `ambiguity_detector.py:67,74`.
- **Side effects of the sweep:**
  - It removes **4 of the 11 clones**: `scripts/polish.py:369-476` is an old copy of `scripts/src/reporting_step.py:108-171,305-336`.
  - It removes 1 complexity hit and 1 DTZ hit.
  - `polish.py`'s `self.processor` and `self.prompt_gen` and its `AmbiguityDetector` import become unused. Delete those too.
- **The config twin of this bug:** in `scripts/config.yaml`, `iterations` (lines 47/51/55) and `settings.output_dir` (line 60) are never read (search for `iterations|output_dir` under `scripts/*.py`). Vulture cannot see YAML.
  - `output_dir`: remove it.
  - `iterations`: **your choice.** The existing P2 entry (`TODO.md:53`) offers (a) implement or (b) remove. My pick is (b): Increment 3's "Add iteration support" is the place to bring iterations back, together with code that reads them. `AGENTS.md:111-114` documents iterations per profile, so (b) must update it too.
- **Risk:** low for the functions with no callers. Higher for the two hooks and for `raw_response`, as above. Total test coverage was not measured.

### E. jscpd, no exclusions: **sweep, then gate**
- **Today:** 11 clones, 187 duplicated Python lines (3.31%) (`jscpd scripts --format python --no-gitignore --reporters console`).
  - 4 vanish with D.
  - 2 are between `model_interface.py` and `session_handlers.py`.
  - 1 is `detection_step.py:92-114` ≈ `reporting_step.py:364-386` (JSON → `Ambiguity` rebuild).
  - 1 is internal to `document_processor.py` (61-69 ≈ 84-92).
  - 3 are entry-script boilerplate (`detect_ambiguities.py`, `init_sessions.py`, `test_sections.py`).
- **Why it is not the 2.76% of the earlier measurement:** its "src" left out `test_*.py`. But `scripts/test_questions.py` and `scripts/test_sections.py` are CLIs, not tests.
- **Gate command trap:** the default run (`jscpd scripts --reporters console`) scans 22 Python files plus 1 JSON file (`templates/*.json`) and 1 YAML file (`config.yaml`), and finds the same 11 Python clones. With `--no-gitignore` and no format filter, the gitignored run output in `scripts/workspace/` and `*.log` files are scanned as well. Use `jscpd scripts --format python --no-gitignore --exit-code`, plus kassenbot's no-exclusion greps. Restricting the format excludes no code. (Moving `workspace_dir` out of `scripts/`, from the existing "execution directory" TODO, would also fix this.)

### F. 1,000-line cap + no-growth list: **gate now, empty list**
- **Today:** the largest file is `questioning_step.py` at 756 lines.
- **Do:** copy `../kassenbot/scripts/check_file_lengths.py` to `tools/` and set `CHECKED_DIR = "scripts"` (line 23).
- **Watch:** the questioning rework (Phase 3-5 plan, @assertion templates) will grow `questioning_step.py`. The cap will force the split before it reaches 1,000.

### G. Pyright: **sweep, then gate at `standard`; strict per module as a ratchet**
- **Step (a), fix the 28 warnings in `scripts/src`:**
  - write `Optional[...]` explicitly;
  - fix the `None` arguments to `_run_command` and `purpose`;
  - narrow `self.model_manager` into a local before the closure;
  - declare `_current_section_id` on the strategy base;
  - delete the three `= "warning"` lines.
- **Step (b), measure the wider config:** try `typeCheckingMode = "standard"`, `include = ["scripts", "tests"]` and `extraPaths = ["scripts/src"]`, and report the before and after counts. `extraPaths` should resolve the entry scripts' and tests' imports; that is expected, not verified. **The size of this step is unknown.** Apply the config in a follow-up card.
- **Strict:** do not start with a strict list. The 868 figure was not split per module. As a first step, a card measures per-module strict counts and lists the modules that are already at 0 (likely the small ones: `env_loader.py` 23 lines, `document_processor.py`, `prompt_generator.py`). Every new module starts strict. A module joins the list when a card touches it and that card's PRD names the edit.

### H. Import-linter: **skip for now**
- Measured import cycles: 0 (earlier measurement).
- Import-linter needs a root package, and this repo is a flat `sys.path` namespace, so a contract would need the layout changed first.
- Converting to a package is a bigger move than its payoff while the repo has 14 modules. Revisit if the questioning rework adds modules.

### I. Test strength: **gate PT now; sweep for test-asserts; diff-cover now on `scripts/src`, widen later**
- **PT rules:** delivery-boy's subset (PT011, PT012, PT015, PT017) has **0 hits**. `ruff check --isolated --select PT --statistics tests` shows only PT009 46, PT027 15 and PT006 2. Gate those four now. This needs them added to ruff's `select` in `pyproject.toml`.
- **Test-asserts check:** `tests/test_session_management.py` is a `unittest.TestCase` file with 61 `self.assert*` calls. delivery-boy's `check_test_asserts.py` counts `assert` statements and `.assert_*` calls only (`../delivery-boy/scripts/check_test_asserts.py:16-32`), so it would fail every test in that file that only uses `self.assertEqual`.
  - Convert the file to pytest asserts. Ruff offers an unsafe fix for PT009/PT027; review the diff.
  - Then copy the check to `tools/` and add it.
- **diff-cover 90% on changed lines:** gate now, starting at `scripts/src`:
  - `pytest --cov=scripts/src --cov-report=xml:temp/coverage.xml`
  - `diff-cover temp/coverage.xml --compare-branch=origin/main --fail-under=90`
  - **Why not all of `scripts/` yet:** most entry scripts are not imported by any test (only `polish` and `test_questions` are). The encoding fix and the `polish()` split both change entry-script lines, and a moved line counts as changed.
  - **Widen to `--cov=scripts`** after a card smoke-tests each entry script's `main()` with stub models.
  - **The cost is unknown.** Total coverage was never measured, in `scripts/src` or elsewhere. Changed but untested lines in `scripts/src` will also be blocked.
- **Found by inspection, not run:**
  - **Order-dependent test file.** `tests/test_intermediate_saves.py:5` imports `testing_step` without the `sys.path` insert that the other files do, and there is no `conftest.py` or `pythonpath` setting. Alone, or under `pytest -n`, that file should fail to import.
  - **Fix:** `pythonpath = ["scripts/src", "scripts"]` in `[tool.pytest.ini_options]`, then remove the per-file inserts.

### J. Candidates outside the core set
- **PLW1514 (`open()` without `encoding=`): sweep, then gate.**
  - **Count:** 33 hits (22 in `scripts/`, 11 in `tests/`), from `ruff check --isolated --preview --select PLW1514 --statistics .`
  - **This is a real bug here:** `report.md` and the polished copy are written with emoji (`scripts/src/reporting_step.py:130,139-144`) through a bare `open(…, "w")` (`scripts/polish.py:319,332`). That fails under a non-UTF-8 locale.
  - **Fix by hand with `encoding="utf-8"`.** Do not use ruff's auto-fix: for py3.10+ it inserts `encoding="locale"`, which keeps the bug. Check this on the first file.
  - **Turning it on:** the rule is preview-only in 0.17.5, so enable it with `preview = true` plus `explicit-preview-rules = true`. That turns on only the preview rules you name.
  - **Untested lines:** the hits include entry-script lines no test runs (`detect_ambiguities.py:52`, `generate_report.py:53,101,109`, `init_sessions.py:47`, `strip_metadata.py:117`, `test_sections.py:45`, `polish.py:95,125,503`). This card needs tests for them or must land before diff-cover widens to all of `scripts/`.
- **DTZ: skip.**
  - **Count:** 4 hits, at `polish.py:61,91,373` and `reporting_step.py:112`.
  - **Why skip:** all of them are local-time stamps for workspace names, the log and the report header. Local time is the intent, and nothing compares these times across machines.
- **BLE001: skip as a gate.**
  - **Count:** 9 hits.
  - **Why skip:** 6 are top-level `except Exception` in CLI `main()`s, which print and exit. That is acceptable.
  - **One to look at, as its own behaviour card:** `scripts/src/model_interface.py:297` swallows *any* model-construction failure and carries on without that model. Fixing it changes behaviour from "skip a broken model" to possibly "abort the run".
- **TID251 banned `subprocess`: sweep, then gate (after T4a).**
  - **Where:** `subprocess` is called in `model_interface.py:70` and `session_handlers.py:91`. Each copy has its own copy of the safety setup: strip `CLAUDECODE`, inject `--setting-sources local`, run with `cwd=_NOHOOKS_DIR`.
  - **The evidence that this costs:**
    - Commit `90e0972` had to change both copies.
    - The JSON-only prompt guard `_GUARD` from `25c6d66` reached only `model_interface.py`. Session-mode prompts go out without it, maybe on purpose (open decision).
  - **The fix:** one runner function, then a ban on `subprocess` everywhere else, as in `../delivery-boy/pyproject.toml:52-81`. The ban needs per-file-ignores for `"tests/**"` (`tests/test_session_management.py:3` imports `subprocess`) and `"scripts/src/cli_runner.py"`. Ship it as its own card.
- **claude-runner: do not adopt here.** This tool also drives the gemini and codex CLIs plus HTTP models. Keep its runner local unless you pick option (a) for the shared plumbing *and* that package grows beyond Claude.

## Refactoring targets, ranked

Ranked on (churn × complexity) and on fit with the planned work. The metrics come from the ruff complexity command (C) and jscpd (E) above. The order is T1, T2, T4, T3, T5, T6, T7: T4 sits above T3 because the real safety fixes landed in the code it covers.

A refactor card here is a **pure move**: behaviour changes get their own cards.

- **T1 · Dead-code sweep** (block D). About 120 lines out of `polish.py`, plus 20 never-referenced symbols and 2 test-only ones in `scripts/src/`.
  - **Why first:** it shrinks the highest-churn file before anyone refactors it, and it removes 4 clones.
  - **Held back:** the two planned hooks (your call) and the Gemini/Codex session attributes (resume check).
  - **Risk:** low.
- **T2 · `polish.py::DocumentPolisher.polish`.** C901 15, 18 branches, 124 statements; changed in 11 commits.
  - **Split:** one method per step:
    - `_extract`, `_init_sessions`, `_test`;
    - `_detect`, which owns the judge-failure exit and session cleanup;
    - `_question`, `_write_outputs`, `_print_summary`.
  - **Separate bug, separate card:** `judge_model` is logged in `__init__` (`polish.py:71,81`) *before* `main()` applies `--judge` (`:526-527`). So `polish.log` always says "claude".
  - **Risk:** medium. Only two stubbed integration tests cover it (`tests/test_questioning_step.py:283,337`). Add one test for the judge-failure path first.
- **T4 · Shared CLI runner.** This is the code every model call goes through. The two copies behave differently, so it is three cards:
  - `CLIModel.query` sends `_GUARD + prompt` (`model_interface.py:72`), returns `{"error": False, "raw_response"}`, and turns timeouts and any `Exception` into dicts (`:93-100`).
  - `_run_command` / `_parse_response` raise `SessionQueryError` and return `{"raw_response"}` with no `error` key (`session_handlers.py:101-117`).
  - **T4a, pure move:** a `cli_runner.py` with `run_cli(cmd, input, timeout) -> CompletedProcess`, which holds the env, flag and cwd guards once. Each caller keeps its own input, `_GUARD` use, return shape and error handling. Also share a `strip_code_fences` helper, but only where the copies behave identically.
    - Covers 2 clones (`model_interface.py:62-72` ≈ `session_handlers.py:83-93`; `:170-178` ≈ `:120-128`), plus a third fence-stripper at `model_interface.py:102-113`.
    - It may not clear the too-many-returns hits on `CLIModel.query` (7) and `OpenAICompatModel.query` (8). If not, they stay allowlisted.
  - **T4b, behaviour:** session prompts get `_GUARD`. Blocked on your decision.
  - **T4c, behaviour:** change the catch-all at `model_interface.py:297`.
  - Then ban `subprocess` elsewhere (TID251, own card).
  - **Risk:** medium. `tests/test_session_management.py` (34 tests) and `tests/test_openai_compat_model.py` (18) cover it.
- **T3 · `reporting_step.py::ReportingStep._generate_comprehension_section`** (C901 17, 18 branches, 61 statements) **and `generate_report`** (C901 16, 16 branches).
  - **Why here:** the questioning rework will change the comprehension report, and no test calls either function today.
  - **Steps:**
    - First, add a characterisation test that renders a fixed `QuestioningResult` and ambiguity list to markdown and compares it with a checked-in expected file. The report stamps `datetime.now()` (`reporting_step.py:112`), so freeze `reporting_step.datetime` with monkeypatch or normalise the `**Date:**` line.
    - Then split: `_verdict_table`, `_consensus_line`, `_question_detail(question)`, `_model_detail(ev)`, and for the main report `_severity_summary` and `_ambiguity_block(amb)`.
  - **Not part of the split:** the three severity-to-emoji maps. They differ: `:130` uses string keys, `:139` uses enum keys, and `:311-316` uses labels such as `"🔴 CRITICAL"` with a `"⚠️"` fallback instead of `"⚪"`. Merging them is its own card, with a reviewed golden-file diff.
  - **Risk:** medium, low once the test exists.
- **T5 · `questioning_step.py::load_question_set_from_dict`.** C901 15, 14 branches.
  - **Split:** `_require_fields`, `_parse_question(idx, data)`, `_validate_point_ids`.
  - **Do it before the @assertion-template rework,** so the new fields go into a small `_parse_question` and not into this function. That fits the backlog item "Rework questioning step based on expert reviews"; it does not fight it.
  - **Risk:** low. It is well tested (`tests/test_questioning_step.py:33-109`, parametrised).
- **T6 · `Ambiguity.from_dict` classmethod.** Replaces the JSON → `Ambiguity` rebuild cloned in `detection_step.py:92-114` and `reporting_step.py:364-386`.
  - **Risk:** low.
- **T7 · Entry-script boilerplate.**
  - **Covers:** 3 clones, `detect_ambiguities.py::main` (52 statements) and `generate_report.py::main` (13 branches, 64 statements).
  - **Do:** move the shared "load config and the sections or results JSON" code into a small `cli_common.py`.
  - **Why last:** 1–3 commits each.
  - **Risk:** low.

## TODO-ready items, in order

**Watched config rule.** delivery-boy raises a hard `gate-config-changed` signal on any change to watched config, in either direction (`../delivery-boy/…/test_integrity.py:604-621`; watch list modelled on `../kassenbot/quality-gate.yaml:58-94`). So:
- Every item that edits `[tool.*]` in `pyproject.toml`, `quality-gate.yaml`, `requirements_test.txt`, `suppressions.txt`, `file_lengths.txt`, a check script or a vulture whitelist must have a PRD that names that edit. Otherwise you make the edit by hand.
- Refactor cards leave their list entries in place. A separate, explicitly specified card shrinks the lists.

**Order.** Items 1–5 are your hand edits, because no card can run until the gate file exists. Each line after that can ship alone unless it says "after" or "blocked".

```
- [P1] [ ] By hand: add requirements_test.txt with exact pins (pytest 8.3.4, pytest-cov 7.0.0, diff-cover 11.0.2, ruff 0.17.5, pyright 1.1.414, vulture 2.16, jscpd 5.4.3), drop ruff/pyright/pytest from requirements.txt, install both in lint.yml and test.yml `2026-11-30` #quality #ci
- [P1] [ ] By hand: set pytest pythonpath to scripts/src and scripts in pyproject.toml and remove the per-file sys.path inserts in tests `2026-11-30` #refactor #tests
- [P1] [ ] By hand: delete the 9 dead noqa comments (7 E402, 2 BLE001), then add tools/check_suppressions.py (scope scripts, tests) and suppressions.txt with the 1 remaining entry `2026-11-30` #quality
- [P1] [ ] By hand: add tools/check_file_lengths.py (scope scripts, cap 1000) with an empty file_lengths.txt `2026-11-30` #quality
- [P1] [ ] By hand: add quality-gate.yaml (tests, ruff check, ruff format --check, pyright, suppressions, file-lengths, `pytest --cov=scripts/src --cov-report=xml:temp/coverage.xml`, `diff-cover temp/coverage.xml --compare-branch=origin/main --fail-under=90`), add PT011/PT012/PT015/PT017 to ruff select in pyproject.toml, watch tools/check_*.py `2026-11-30` #quality #delivery-boy
- [P1] [ ] Delete the dead DocumentPolisher methods _create_ambiguity_detector, _generate_report, _create_polished_version and the attributes/imports only they used `2026-11-30` #refactor #dead-code
- [P1] [ ] Delete the 20 unreferenced symbols vulture lists in scripts/src, keeping QuestioningResult.to_ambiguities until its keep/delete decision `2026-11-30` #refactor #dead-code
- [P1] [ ] Delete SessionManager.list_sessions and build_section_prompt with their two tests `2026-11-30` #refactor #dead-code
- [P1] [ ] Remove strategy_name and Interpretation.raw_response, updating constructor calls in tests/test_shared_ambiguity_detection.py, test_judge_fail_fast.py, test_judge_prompt_content.py and scripts/src detection_step.py, questioning_step.py, reporting_step.py, ambiguity_detector.py `2026-11-30` #refactor #dead-code
- [P1] [ ] Check whether `codex exec resume <id>` and `gemini --resume <id>` work; if yes pass session_id through in query_session, if no record the evidence, and in both cases remove any _session_id/_session_num still unread `2026-11-30` #bug #sessions
- [P1] [ ] Blocked on Nik's keep/delete choice: delete QuestioningResult.to_ambiguities and Ambiguity.suggested_fix, or add them to a watched vulture whitelist `2026-11-30` #dead-code #blocked
- [P1] [ ] Blocked on the to_ambiguities/suggested_fix choice: add vulture at 60 on scripts to quality-gate.yaml, after the dead-code and resume-check items `2026-11-30` #quality #dead-code #blocked
- [P1] [ ] Remove dead `settings.output_dir` from scripts/config.yaml and docs `2026-11-30` #refactor #config
- [P2] [ ] Blocked on Nik's choice for `iterations`, (a) implement or (b) remove; if (b) remove it from scripts/config.yaml, docs and AGENTS.md:111-114 (replaces the existing iterations entry) `2026-11-30` #config #blocked
- [P1] [ ] Log the judge model after the --judge override so polish.log names the judge actually used `2026-11-30` #bug
- [P1] [ ] Add encoding="utf-8" to the 33 text-mode open() calls and enable PLW1514 via explicit preview rules in pyproject.toml, testing changed lines or landing before diff-cover widens to all of scripts `2026-11-30` #bug #quality
- [P2] [ ] Fix the 28 pyright warnings in scripts/src and remove the three warning downgrades from pyproject.toml `2026-11-30` #quality #types
- [P2] [ ] Measure pyright counts with standard mode, include scripts+tests and extraPaths scripts/src, and report before/after without committing the config `2026-11-30` #quality #types
- [P2] [ ] After that measurement, fix what it found and set standard mode, include scripts+tests and extraPaths scripts/src in pyproject.toml `2026-11-30` #quality #types
- [P2] [ ] Convert tests/test_session_management.py to pytest asserts, add tools/check_test_asserts.py and its quality-gate.yaml check `2026-11-30` #tests #quality
- [P2] [ ] After the resume check: drop the unused `question` parameter of _build_issue_description, enable ruff C901/PLR0911-0915/ARG for scripts and allowlist the remaining hits in suppressions.txt `2026-11-30` #quality
- [P2] [ ] Add a test for the judge-failure path of DocumentPolisher.polish `2026-11-30` #tests
- [P2] [ ] After the judge-failure test, split DocumentPolisher.polish into one method per pipeline step as a pure move, leaving suppressions.txt entries in place `2026-11-30` #refactor
- [P2] [ ] Smoke-test each entry script's main() with stub models, then widen diff-cover in quality-gate.yaml from --cov=scripts/src to --cov=scripts `2026-11-30` #tests #quality
- [P2] [ ] Move the CLI subprocess call into cli_runner.run_cli (and share identical code-fence stripping) as a pure move, each caller keeping its own input, guard, return shape and error handling `2026-11-30` #refactor #duplication
- [P2] [ ] After run_cli exists, ban subprocess via TID251 in pyproject.toml with per-file-ignores for tests/** and scripts/src/cli_runner.py `2026-11-30` #quality
- [P2] [ ] Blocked on Nik's decision: send the JSON-only _GUARD with session-mode prompts `2026-11-30` #bug #sessions #blocked
- [P2] [ ] Behaviour change: stop model_interface.py:297 swallowing every model-construction failure, with a test for what happens instead `2026-11-30` #bug
- [P2] [ ] Add a golden-file test for ReportingStep.generate_report including the comprehension section, with the date frozen or normalised `2026-11-30` #tests #reporting
- [P2] [ ] After the golden-file test, split ReportingStep.generate_report and _generate_comprehension_section into per-block helpers as a pure move, leaving suppressions.txt entries in place `2026-11-30` #refactor #reporting
- [P3] [ ] After the golden-file test, merge the three severity emoji maps into one module constant and review the golden-file diff `2026-11-30` #refactor #reporting
- [P2] [ ] Split load_question_set_from_dict into field, question and point-id helpers before the questioning rework, leaving suppressions.txt entries in place `2026-11-30` #refactor #questioning
- [P2] [ ] Add Ambiguity.from_dict and use it in detection_step and reporting_step `2026-11-30` #refactor #duplication
- [P3] [ ] Move shared entry-script loading into scripts/cli_common.py, remove any remaining clones (including document_processor.py:61-69/84-92), then add jscpd on scripts with --format python --no-gitignore to quality-gate.yaml `2026-11-30` #refactor #duplication #quality
- [P3] [ ] Measure per-module pyright strict counts and add the modules at 0 to a strict list in pyproject.toml `2026-11-30` #types
- [P3] [ ] After the refactor cards, shrink suppressions.txt and file_lengths.txt to match the code, naming each removed entry in the PRD `2026-11-30` #quality
```

## Open decisions for Nik

- **`iterations`:** (b) remove it (my pick) or (a) implement it. Block D.
- **Planned hooks:** keep `QuestioningResult.to_ambiguities` and `Ambiguity.suggested_fix` for the rework and Increment 3? If yes, they go in a watched vulture whitelist. If no, delete them and the gate needs no whitelist for them. Block D.
- **Session-mode prompts and `_GUARD`:** should they get the JSON-only guard? `session_handlers.py` never adds it. That may be deliberate, because the init prompt carries the document. T4b waits on this.

## Adversarial review

This proposal was attacked by an independent reviewer that re-ran the numbers, and the text above already includes the results.

| ID | Finding | Disposition |
|---|---|---|
| S1 | Cards that turn checks on or shrink lists edit watched config, which raises a hard signal | Adopted |
| S2 | diff-cover 90% would block cards that change untested lines | Adopted (it starts at `scripts/src` and widens after smoke tests) |
| S3 | Three "refactor" targets (T2, T3, T4) changed behaviour | Adopted |
| S4 | The dead-code sweep deleted planned hooks and understated the cost of removing `raw_response` | Adopted |
| S5 | The permanent ARG002 allowlist rested on an unverified CLI limit and may hide a bug | Adopted |
| S6 | A TODO item acted on the undecided `iterations` choice | Adopted |
| W1 | Only 16 of the 28 pyright warnings are implicit-Optional, not 26 | Adopted |
| W2 | The default jscpd run did scan the Python files, not just 1 JSON and 1 YAML file | Adopted |
| W3 | 9 of the 10 suppression comments already suppress nothing | Adopted |
| W4 | The churn summary contradicted the table, and T4 deserved a higher rank | Adopted |
| W5 | The gate item missed the `select` edit and watch-list paths, and items 1–5 are hand edits | Adopted |
| W6 | The `subprocess` ban would hit tests and the runner itself | Adopted |
| W7 | The report golden file would change with the date | Adopted |

## Glossary

- **ARG**: ruff rules for unused function and method arguments. ARG002 is the one for methods.
- **BLE001**: ruff "blind except", which flags `except Exception:`.
- **C901**: McCabe cyclomatic complexity (limit 10).
- **Characterisation / golden-file test**: records today's output in a checked-in file and fails if it changes.
- **Clone**: a block jscpd finds copied, token for token, elsewhere.
- **diff-cover**: fails if changed lines are less than N% covered by tests.
- **DTZ**: ruff rules against timezone-naive `datetime` calls.
- **E402**: import not at the top of the file.
- **jscpd**: a copy-paste detector.
- **PLR0911/0912/0913/0915**: too many returns (6) / branches (12) / arguments (5) / statements (50).
- **PLW1514**: `open()` in text mode without `encoding=`.
- **PRD**: the written spec for one delivery-boy card.
- **PT**: ruff's pytest-style rules.
  - PT009/PT027: unittest-style assertions.
  - PT011/012/015/017: overly broad `pytest.raises` and assertion-free fails.
- **Pure move**: a refactor that relocates code without changing what it does.
- **Ratchet**: a check that starts with an allowlist which should only shrink.
- **SHA**: git commit hash.
- **Smoke test**: a minimal test that runs something end to end to show it does not crash.
- **Strict**: pyright's strictest checking mode.
- **TID251**: ruff's banned-API imports rule.
- **Vulture**: a dead-code finder. 60 is its minimum confidence level, in percent. A **whitelist** is a file of names it should ignore.
- **Watched config**: files whose edits make delivery-boy raise `gate-config-changed`.
