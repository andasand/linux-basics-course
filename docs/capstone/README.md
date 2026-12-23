# Linux fundamentals learning: capstone dossier

**Documentation baseline:** December 23, 2026. **Status:** proposed capstone-style framework for review; not a university-approved submission or a runtime validation.

Current: learning notes with original course attribution retained.

## Contents

1. [Proposal and problem statement](#proposal-and-problem-statement)
2. [Research and precedent](#research-and-precedent)
3. [Requirements and acceptance criteria](#requirements-and-acceptance-criteria)
4. [Architecture and system design](#architecture-and-system-design)
5. [Ethics, responsibility and sustainability](#ethics-responsibility-and-sustainability)
6. [Implementation and milestones](#implementation-and-milestones)
7. [Evaluation and evidence](#evaluation-and-evidence)
8. [Reflection and demonstration](#reflection-and-demonstration)

## Proposal and problem statement

Current: learning notes with original course attribution retained.

**Research question:** How can learners convert Linux reading into repeatable and safely evaluated command-line skills?

**Objective:** Practice shell navigation, file inspection and permission reasoning using an isolated temporary workspace.

**Scope:** Document and evaluate existing artifacts or explicitly planned work. New functionality, deployments and academic submissions require a separate decision.

## Research and precedent

Use the repository artifacts below as primary project evidence. Distinguish design/learning notes from implemented code and test results. For the next research iteration, record author or organization, publication date, source, relevance, limitations and access date for each external source. Do not treat planned criteria or illustrative examples as measured evidence.

- [README.md](../../README.md)
- [docs/02-Working-With-Shell-Part-I/02-Basic-Commands.md](../../docs/02-Working-With-Shell-Part-I/02-Basic-Commands.md)
- [docs/06-Security-and-File-Permissions/05-File-Permissions.md](../../docs/06-Security-and-File-Permissions/05-File-Permissions.md)

## Requirements and acceptance criteria

- **CAP-01:** Explain commands before execution.
- **CAP-02:** Protect existing files.
- **CAP-03:** Validate expected results and document errors.

These CAP labels are documentation-review criteria only, not replacements for existing requirement IDs. Keep a trace from each criterion to an artifact, test, or documented gap.

## Architecture and system design

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Read lesson"] --> N1["Predict behavior"]
    N1["Predict behavior"] --> N2["Run isolated exercise"]
    N2["Run isolated exercise"] --> N3["Verify result"]
    N3["Verify result"] --> N4["Reflect"]
    N4["Reflect"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.

## Ethics, responsibility and sustainability

Keep source attribution; do not present course material as original; avoid privileged or destructive commands and real system modification.

Sustainability includes environmental impact (bounded resource use), social impact (equitable access, privacy and harm reduction), and institutional durability (maintainable code, traceable decisions and honest evidence). Review these dimensions alongside each requirement and keep a decision record when they conflict.

## Implementation and milestones

1. Work through lesson order.
2. Write small original exercises.
3. Verify output in a temporary workspace.
4. Note assumptions and portability.

**Illustrative code example** — original teaching snippet, not a claim that the repository uses this exact code. It has not been executed for this documentation change.

```bash
# Harmless example in a newly allocated temporary directory.
lab=$(mktemp -d)
printf 'one\ntwo\n' > "$lab/example.txt"
wc -l "$lab/example.txt"
```

Use small reviewable changes with explicit tests; preserve the current implementation and applicable milestone and deployment restrictions.

## Evaluation and evidence

**Proposed acceptance targets / checks** (not test results): Predict the output of three exercises correctly; demonstrate read-only inspection and permission explanation; document mistakes.

| Evidence to record | Current dossier status |
| --- | --- |
| Existing source baseline | Linked in research section |
| Test run, command, environment and commit | Not executed in this documentation pass |
| Measured results and exceptions | Pending an approved evaluation |
| Independent walkthrough and limitations | Pending review |

Record expected versus observed outcomes, test fixtures, date, and unresolved issues. Do not promote an unverified target to a verified result.

## Reflection and demonstration

Explain what each command does and how an isolated exercise protects existing data.

After evaluation, record: what worked; what did not; which design choice changed and why; how ethical and sustainability constraints affected the result; what evidence supports the conclusion; and the next decision. A capstone is complete only when its claims and limitations can be independently explained.
