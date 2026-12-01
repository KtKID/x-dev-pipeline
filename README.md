# x-dev-pipeline

[中文说明](./README_zh.md)

**Current release:** v1.0.0

> An auditable development workflow for AI coding agents: confirm requirements, write down the technical design, trace key constraints, and support delivery conclusions with real evidence.

## Contents

- [1. Installation](#1-installation)
- [2. Skills](#2-skills)
  - [2.1 Main line](#21-main-line)
  - [2.2 Small tasks](#22-small-tasks)
  - [2.3 Finding and fixing problems](#23-finding-and-fixing-problems)
  - [2.4 Audits](#24-audits)
  - [2.5 Helpers (in testing)](#25-helpers-in-testing)
  - [2.6 Evaluation tools](#26-evaluation-tools)
- [3. Eval (being improved)](#3-eval-being-improved)
- [License](#license)

## 1. Installation

You need git and Python 3. The scripts behind the main line, x-cr, and x-code-audit use only the Python standard library. Development measures coverage, so your project needs a coverage tool for its language.

The repository contains manifests for Claude Code and Codex:

```text
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
.codex-plugin/plugin.json
.agents/plugins/marketplace.json
```

### 1.1 Claude Code

One-line install (requires bash):

```bash
curl -fsSL https://raw.githubusercontent.com/KtKID/x-dev-pipeline/main/install.sh | bash
```

The script places the repository in `~/.claude/plugins/x-dev-pipeline` and registers the plugin. Running it again updates the installation: it resets that directory to the remote `main`, so your edits to repository files there are lost.

Manual install:

```bash
git clone https://github.com/KtKID/x-dev-pipeline.git ~/.claude/plugins/x-dev-pipeline
claude plugin marketplace add ~/.claude/plugins/x-dev-pipeline/.claude-plugin/marketplace.json
claude plugin install x-dev-pipeline@x-dev-pipeline --scope user
```

### 1.2 Codex

Manual install: add the repo entry from `.agents/plugins/marketplace.json` to your marketplace, restart Codex, and install `x-dev-pipeline` from the local plugin directory.

On Windows, you can run this from the root of a cloned repository:

```powershell
.\install-codex.ps1
```

The script syncs the repository to `~/.codex/plugins/x-dev-pipeline` and updates the marketplace configuration. The sync is a mirror, so extra files in the target directory are deleted. Restart Codex afterwards.

### 1.3 First command

After installing, start by describing a requirement:

```text
/x-ask-spec add a dark mode toggle to the settings page
```

## 2. Skills

Full requirements follow the design-first main line. Small, low-risk changes with a clear scope go through `x-qdev`, where one agent does the whole job. Both paths use the same `xdev start / coverage / check`.

```mermaid
flowchart LR
    A["x-ask-spec<br/>clarify, then write the spec"] --> B["x-tech-design"]
    B --> C["x-req"]
    C --> D["x-dev<br/>implement + all tests green + 100% coverage"]
    D --> E["x-verify-spec<br/>acceptance: feature check + xdev check"]
    E --> G["Delivery"]
    Q["x-qdev<br/>small task: one task document"] --> E
```

Stable IDs connect requirements, design, tasks, and evidence, so each step can be traced to its basis, implementation, and actual result. What a script can decide (IDs, statuses, whether tests pass, whether coverage is 100%) is handled by `xdev`; agents do what a script cannot. The main line produces:

| Artifact | Owns |
|---|---|
| `spec.md` | User-visible features, acceptance scenarios, and confirmed key constraints |
| `tech-design.md` | Technical boundaries, design items, and numbered test cases |
| `dev-checklist.md` | The single delivery file of a task: rows, scenario and test-case references, progress, and a closing "结果" (results) section with the case-to-test mapping, changed-line coverage, and issue handling |
| `evidence/` | Raw output: test logs, the coverage record, screenshots, manual verification notes, the feature-check receipt |

### 2.1 Main line

#### x-ask-spec

- **What it does:** Works the requirement out with you, then writes it into a spec. The agent restates its understanding in plain words, then asks 2–3 questions per round across five categories: normal case, edges, failures, what is out of scope, and how done is judged. It writes only after you accept the final restatement. Before writing, it also lists which spec each scenario goes into and asks you to confirm that together with the new content.
- **When to use it:** To add a feature, change existing behavior, discuss a product trade-off, or settle acceptance criteria. Start here even with a single line such as "add export to the list". Discussion without a document is fine too.
- **Output:** `docs/spec/<spec-name>/spec.md`.
  - One spec owns one block of data and is maintained over time; see the [spec scope rules](skills/x-ask-spec/references/spec-scope.md).
  - Features are numbered `featNN` and described with GIVEN / WHEN / THEN scenarios.
  - Key constraints are numbered `C1`, `C2`; requirements on code organization start with "架构：" (architecture). Constraints only limit how work is done; it is not done while a scenario is unfinished.
  - One phase holds at most 5 features and the rest are marked phase 2 or 3. Open questions go into the spec's open-items section.

#### x-tech-design

- **What it does:** Turns this round's requirements into boundaries for development and acceptance: required interfaces, data ownership, state after failures, and numbered test cases. Developers choose the internal implementation. Each feature's delivery path needs Smoke coverage.
- **When to use it:** After the spec is confirmed and before splitting tasks. The design does not need your sign-off; you are asked only about trade-offs that would change the product's behavior.
- **Output:** `tech-design.md` next to the spec. Design items are numbered `D01`, `D02`, each pointing to its scenarios and constraints. When requirements change, follow the IDs as described in [change sync](skills/x-tech-design/references/change-sync.md).

#### x-req

- **What it does:** Splits this round's requirements into independently deliverable tasks, assigns scenarios, constraints, and test cases to rows, and forms parallel groups. The workload determines the number of groups; rows that change the same file must share a group.
- **When to use it:** After the technical design, when you are ready to develop.
- **Output:** `docs/spec/<spec-name>/tasks/<task-name>/dev-checklist.md` with a task table, an affected-files tree, and a risk level. Rows involving login and permissions, migration of existing data, protection against concurrency or duplicates, or irreversible operations are high risk and cannot be verified by unit tests alone.

#### x-dev

- **What it does:** Executes one task at a time. For new behavior that can be automated, it writes the test first, confirms it fails because the behavior is missing, then implements it. Done requires both: the project's full test suite passes, and tests execute 100% of the changed code lines. When the checklist has several parallel groups, they can go to multiple sub-agents, with the main agent verifying and merging; see [multi-agent development](skills/x-dev/references/parallel-dev.md).
- **When to use it:** Once `dev-checklist.md` is ready.
- **Output:** Code and tests, the "结果" section at the end of `dev-checklist.md`, and raw output in `evidence/`. For web UI changes, the agent operates the feature in a browser and takes screenshots.

##### xdev commands

`skills/x-dev/scripts/xdev.py` is the single entry point for the main-line scripts. Below, `xdev` means `python3 <x-dev skill dir>/scripts/xdev.py`.

```text
scaffold <task-dir>               create the checklist, fill headers and the decomposition baseline
validate [task...]                structure, IDs, parallel groups, dependencies, risk
status / graph <task-dir>         progress; dispatch batches by group and dependency
impact / baseline <task-dir>      list what to sync after requirement changes; record a new baseline
start <task>                      record the code baseline (git HEAD)
coverage <task> --cmd ... --report ...   run tests, compute changed-line coverage, exit 1 below 100%
check <task>                      mechanical delivery check
usage start|fill|sum <spec.md>    record and total token usage
verify <task-dir>                 legacy contract packages only
```

`<task>` is a regular task directory; `start`, `coverage`, and `check` also accept a qdev task `.md`. Coverage reads lcov, Cobertura XML, coverage.py JSON, and Go coverprofile, and counts only code lines changed since the code baseline; test files and documents do not count. See the [evidence conventions](skills/x-dev/references/test-reporting.md) for per-language commands.

Legacy `spec_version: 3` contract packages are still handled by the old scripts. The historical `dev-pipeline/tasks/` directory remains a readable archive without runtime validation or orchestration.

##### Status markers

| Marker | Meaning |
|--------|---------|
| `[ ] ⏳` | Not started |
| `[ ] ▶️` | In progress |
| `[ ] 🟡` | Awaiting verification (worker returned, not merged yet) |
| `[!] 🔴` | Failed during development |
| `[x] 🟢` | Tests passed, cases registered |
| `[x] ✅` | Done (x-verify-spec acceptance passed) |
| `[ ] ↗️` | Escalated to the user or the main line |

##### Token usage

Each phase's usage is recorded in the "用量" (usage) table of its spec, one row each for requirement discussion, resuming development in a new session, and bug fixing. `xdev usage start` adds a row, `xdev usage fill` fills in the numbers when acceptance passes or a bug fix ships, and `xdev usage sum` totals them by phase and tool. The numbers come from local Claude Code or Codex session records; cloud sessions cannot be read. The two tools count differently, so their totals are kept separate.

#### x-verify-spec

- **What it does:** The single acceptance after development, limited to this round's task document, spec, and tech-design. It has two steps:
  1. **Feature check:** one sub-agent on a cheap model looks for missing or unrequested work and checks that tests really assert what the scenarios require.
  2. **`xdev check`:** a script checks IDs, statuses, the scenario-to-case-to-test mapping, test results, changed-line coverage, and the feature-check receipt.
- **When to use it:** After `x-dev` or `x-qdev`. Risk Q0 (purely technical, no scenarios) and qdev changes without scenarios skip the feature check. For qdev, three more items are checked by hand, including the spec confirmation record.
- **Output:** A verdict: passed, failed, or incomplete. The feature-check receipt is saved as `feature-check.md`. P0 and P1 issues go back to the developer, P2 is only recorded, with at most 3 fix rounds.

Project-wide constraints, development rules, code style, dead code, and performance are not checked per task; [audits](#24-audits) cover them.

### 2.2 Small tasks

#### x-qdev

- **What it does:** One agent completes a small change in one task document with five sections: requirements and changes, lean technical design, test cases and changes, implementation, and results. Testing and coverage rules match `x-dev`.
  - When a change needs new or changed scenarios or constraints, it first shows you the target spec, the exact spec increment, and the approach, then continues without stopping once you confirm. Changes that only add a changelog line do not stop.
  - It calls `x-tech-design` for a new spec, scenarios spanning two or more specs, or more than 3 source files.
  - If any [risk rule](skills/x-qdev/references/risk-rules.md) applies, it stops and hands over to the main line.
- **When to use it:** Small, low-risk features, configuration changes, and fixes with a clear scope. Bugs you report directly also go here.
- **Output:** `docs/spec/<spec-name>/tasks/task-<name>.md`, a sibling `task-<name>-evidence/` directory, and the updated spec.

### 2.3 Finding and fixing problems

#### x-cr

- **What it does:** Checks whether code is correct. It first finds what to judge against (spec scenarios, constraints, and design items; without a spec, interface docs, callers, and existing tests), then builds a minimal counterexample per rule and follows the code path. When a known bug has an unclear cause, it eliminates possible causes one by one. It only writes a report and changes neither code nor spec.
- **When to use it:** "This result is wrong", "find the cause", or a correctness review of a module, file, diff, or PR.
- **Output:** A CR report `cr-<timestamp>.md` in the task's CR directory, or in `reports/cr/` at the repository root when there is no task. Issues are numbered `B1`, `B2` and rated P0, P1, or P2.

#### x-fix

- **What it does:** Fixes the issues in a CR report one by one. Each P0 and P1 gets a test that fails before the fix and passes after it, and the project's full test suite is run. It does not fix anything outside the report.
- **When to use it:** After `x-cr` produces a report and you want it fixed. Bugs you report directly go to `x-qdev`; acceptance issues are fixed by the developer within the original task.
- **Output:** Code and test changes, with results and evidence written back into the same CR report.

### 2.4 Audits

#### x-code-audit

- **What it does:** Looks for gradual decay across the project or in chosen modules, in six levels from cheap to expensive: L1 tooling setup, L2 dead code, L3 docs against code, L4 module review, L5 architecture review, and L6 performance. What a script or tool can decide is not left to a model reading code.
- **When to use it:** Suited to a nightly run (full the first time, then what changed since the last audit), or on demand for one module. You set up the schedule yourself.
- **Output:** One report per run, `reports/audit/audit-<check ID>.md`, with issues ordered from P0 to P2, each stating the problem, impact, location, and evidence. Audits do not change code, configuration, or documents.

#### x-verify-tech

- **What it does:** Checks the implementation against the technical design, the [shared development rules](skills/x-tech-design/references/development-rules.md), and architecture constraints. It lists the constraints first, then compares the code, runs whatever checks can run, and marks each item passed, failed, or unverified.
- **When to use it:** It is the method the architecture level of `x-code-audit` uses for established designs and constraints, and it can be called on its own. Per-task acceptance does not run it.
- **Output:** On its own, a receipt in the conversation; within an audit, results go into the audit report.

### 2.5 Helpers (in testing)

> The 5 skills in this section are still in testing.

#### x-adversarial-risk (in testing)

- **What it does:** Reviews a spec's risk assumptions: it retrieves relevant past failures, builds minimal counterexamples, and adds a scenario when the existing ones cannot tell correct from incorrect behavior. With your confirmation it can also run without the corpus.
- **When to use it:** After the spec and before splitting tasks, for higher-risk requirements.
- **Output:** An updated spec with any added scenarios and an adversarial review record.

#### x-bug2rag (in testing)

- **What it does:** Turns bugs into reusable failure lessons: the situation, the wrong implementation, the right one, and how to tell them apart. It keeps only entries that apply beyond one project.
- **When to use it:** After fixing a bug worth remembering, or to extract lessons in bulk from CR reports, retrospectives, or issue lists.
- **Output:** A user-level corpus, by default `~/.x-dev-pipeline/rag/risk-catalog.md`.

#### x-dev-rag-call (in testing)

- **What it does:** Uses a local embedding model to retrieve the most relevant passages from Markdown or plain-text files or directories you specify. It needs `uv`; the default command runs offline, so dependencies and the model must already be cached.
- **When to use it:** To find relevant entries in a mistake or lesson collection. `x-adversarial-risk` also uses it.
- **Output:** The top N passages and their sources.

#### x-feat-doc (in testing)

- **What it does:** Documents a feature module in plain language: functionality, design rationale, usage, code walkthrough, and an index of related specs. It asks you about unsupported claims or marks them as unconfirmed.
- **When to use it:** To document a module, tidy its readme, or learn which specs it was built from.
- **Output:** A `readme.md` in the module directory, delivered first as a draft for your review.

#### x-multi-llm-align (in testing)

- **What it does:** Has two sub-agents, each representing one implementing side, review and revise one agreement over several rounds. You pass feedback between them and make the key decisions.
- **When to use it:** To align API protocols, data structures, or flows.
- **Output:** A discussion document appended round by round, recording feedback, decisions, and reasons.

### 2.6 Evaluation tools

These two skills evaluate the pipeline itself and are not needed for ordinary development.

#### pipeline-eval-report

- **What it does:** Grades a real pipeline run against a rubric, records evidence, deductions, and the earliest stage where each problem appeared, and collects token usage and duration.
- **When to use it:** To review specs, checklists, code, or acceptance results a model produced for a task, or to compare models or versions. Runtime data comes from Mavis's local database.
- **Output:** Run records and `evaluation-report.md` under `pipeline-data/runs/<run-id>/`.

#### pipeline-efficiency-benchmark

- **What it does:** Compares quality and cost before and after a skill change in isolated workspaces: scores, tokens, duration, tool calls, and money.
- **When to use it:** To decide whether a skill optimization is worth adopting. Requires Python 3.10 or later.
- **Output:** Run records for each iteration, a cross-run comparison, and an acceptance report.

## 3. Eval (being improved)

> This chapter is still being improved. It has not been confirmed that the current questions can really expose problems in the skills. The next step is to design questions as test cases, each testing a different aspect of its skill. Until then, this chapter covers only the method and the limits of the conclusions, without listing questions or scores.

### 3.1 How we test, and what scores do and do not show

**How we test**

The current questions come in two kinds and live in [`evals/`](evals/):

| Kind | Method | Grading |
|---|---|---|
| Judgment | A cheap model reads specified rule files and a set of fictional situations, then states its decisions | A script compares them with preset answers |
| Hands-on | The skill actually runs on small projects seeded with problems and traps | A script checks the output, such as reports and changes; some fix tasks also run tests the answering agent cannot see |

Rules that can be checked mechanically (ID references, acyclic dependencies, coverage checks, and so on) are covered separately by unit tests in [`test/`](test/), with no model grading.

Answers and testing notes live in `evals/answers/`, which the prompts tell the answering agent not to read. Questions and answers share one repository, so this isolation relies mainly on prompt instructions.

**What scores show**

- **Judgment:** Whether the tested model reaches the expected decision given those rule files and questions. A wrong answer is a reason to check whether the rule is unclear, the question is flawed, or the model judged wrongly.
- **Hands-on:** Whether, in these small projects, the seeded problems were found, the traps avoided, and the output met the scripted checks.
- **Script tests:** Whether the mechanical rules they cover behave as expected.

**What scores do not show**

- **Whether a skill has problems in real development.** Every judgment prompt specifies which files to read, and many also limit the possible answers, so they do not test whether a skill triggers correctly or whether the whole workflow is followed.
- **Coverage, from the number of questions.** Several current questions test the same rule.
- **That a skill is sound, from a perfect score.** Some questions and rules were revised after wrong answers and rerun, so this is not a blind test.
- **That using the pipeline beats not using it.** There is no control group without the skills.
- **That the whole chain is reliable.** There is no hands-on task yet that goes from spec through technical design to development.
- **That results are stable or carry over to other models and projects.** The hands-on projects are small and have few runs.

## License

MIT
