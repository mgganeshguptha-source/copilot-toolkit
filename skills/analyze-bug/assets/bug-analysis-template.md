# Bug analysis — <story id>: <one-line title>

<!--
TEMPLATE RULES
- Keep every section, in this order, with these headings.
- Cite code as repo/relative/path.ext:LINE. Cite code in another repo as
  <owner/name>:path.ext:LINE. Cite only files that were read.
- "None found" always names what was searched.
- Do not add a commit id or branch: the harness records the analysed source
  above section 1 when it publishes this document.
- Do not write a release scope section: the harness writes it, from the bug
  report's Release PRs and the "Files the recommended option changes" table.
- Remove these comment blocks and all <placeholder> text from the output.
- Sections 6, 7, 8, 12 and 13 are for a Defect only. For Not a defect or Not
  established write "Not applicable — verdict is <verdict>." in each, and
  "None." under "Files the recommended option changes".
-->

## Verdict

- **Verdict:** <Defect / Not a defect / Not established>
- **Reason:** <Not a defect only: data / environment / config / downstream service / as designed; otherwise "Not applicable">
- **Basis:** <one or two sentences with the decisive citation: the defective line; or the correct code plus the outside evidence (log line, payload field, config value, requirement); or why the evidence cannot decide>
- **Next step owner:** <who acts next: this team (fix), data team, operations, the other service's team, product (change request), or the reporter (evidence)>

<!--
Defect: the code is wrong for valid input, proven by a cited chain.
Not a defect: the code is correct AND supplied evidence proves the cause is
outside it. Code that only reads as correct is not enough.
Not established: anything short of proof either way. Not a finding that the
code is correct. Fill "Evidence that would settle it" in section 11.
-->

## 1. Symptom

- **Expected:** <what should happen>
- **Actual:** <what happens; the exact error text>
- **Where:** <endpoint / screen / job>
- **Who is affected and how often:** <always / under which conditions>

## 2. Evidence supplied

| Evidence | What it shows |
|---|---|
| <stack trace / log extract / reproduction steps / screenshot / payload> | <one line> |

**Not supplied:** <evidence that is absent and would have helped, or "Nothing missing">

## 3. Execution path

From the entry point to the failure, one step per line.

1. `<path:line>` — <what happens here>
2. `<path:line>` — <what happens here>

## 4. Root cause

- **Defect:** <the specific wrong code and what is wrong with it>
- **Location:** `<path:line>`
- **Trigger:** <the data or sequence that makes the defect show>
- **Why it produces the symptom:** <symptom → path → defect, each link cited>

<If not established: write "Not established.", then the paths checked (cited),
"No defect found in the paths above", every cause still open (code causes
included) and why the evidence cannot decide. Do not choose one.>
<If not a defect: write "No defect.", the lines that handle the reported input
correctly, and the outside cause with its evidence (or, for "as designed", the
requirement or AC that defines the behaviour).>

## 5. Alternatives ruled out

| Other possible cause | Ruled out because | Evidence |
|---|---|---|
| <cause> | <reason> | `<path:line>` or the log line |

<Causes the evidence cannot rule out are listed as "Still open" and raised in
section 11.>

## 6. Fix options

### Option A — <short name> (recommended)

- **Change:** <what changes, in words>
- **Symbols touched:** <class.method, field, endpoint, DTO, config key, template>
- **Trade-off:** <what this option costs or risks>

### Option B — <short name>

- **Change:** <what changes>
- **Symbols touched:** <...>
- **Trade-off:** <...>

**Recommendation:** <which option and why>

### Files the recommended option changes

Every file the recommended option creates or edits, tests included, one row
each: its repository (owner/name, never "this repo") and its path in backticks.
The fix may belong in another repo than the one analysed; the harness reads
this table to record where. When more than one repo changes, order the rows by
repo in the order the repos must be built (provider before consumer). When the
bug report names release pull requests, the harness compares each row with the
files the release changed in that repo and flags every file outside them for
the reviewer; for such a file, the last column says why the fix cannot be made
inside the release's files. If the fix changes no file, write the single line
`None.` instead of the table.

| Repository | File | Change | Why this file must change |
|---|---|---|---|
| <owner/name> | `<path>` | <new / edit: what changes> | <reason; for a file outside the release, why the fix cannot stay inside it> |

### Contract dependencies

One row per repository in the files table. Required when the fix changes more
than one repository; each repository's build run uses its own row. Write None,
or the owner/name of the repository whose new or changed contract (API, DTO,
OpenAPI file, NgRx store) this repository's change needs — a consumer names its
provider.

| Repository | Requires a new or changed contract from |
|---|---|
| <owner/name> | <None, or owner/name of the provider> |

## 7. Impact analysis (recommended option)

One row per affected thing. "How found" is the search term or the reference
followed.

### 7.1 Callers and usages

| Symbol touched | Used by | Location | Why affected | How found |
|---|---|---|---|---|
| <symbol> | <caller> | `<path:line>` | <reason> | <search term> |

<Or: `<symbol>: none found (searched "<term>", "<term>")`>

### 7.2 Contracts and shared objects

API responses and requests, the OpenAPI file, DTOs, shared stores (NgRx),
events, configuration keys.

| Object | Change | Location | Consumers |
|---|---|---|---|
| <object> | <what changes, or "unchanged"> | `<path:line>` | <in this repo: list; other repos: "not verified from this repository"> |

### 7.3 Data

Entities, queries, stored data, migrations, existing records affected by the
defect or by the fix.

<items, or "None found (searched ...)">

### 7.4 User interface

Screens, templates, messages, routes.

<items, or "None found (searched ...)" / "Not applicable: backend-only repository">

### 7.5 Other repositories

<Repositories that call or consume the touched code, as far as this repository
shows (client names, base URLs, shared libraries). State clearly: "Not verified
from this repository."  Or: "No contract surface is touched.">

## 8. Regression scope

| # | What to verify | Covers impact item | Method | Detail |
|---|---|---|---|---|
| 1 | The bug itself: fails before the fix, passes after | Root cause | Automated test (to add) | <what it asserts> |
| 2 | <behaviour> | <7.x item> | Automated test (existing) / Automated test (to add) / Manual check / Cannot be verified today | <test class, steps, or why not> |

## 9. Evidence limitations

What could not be established, and why.

- <limit>

## 10. Files and symbols relied on

Every file and symbol the root cause and the impact items rest on.

| File | Symbols |
|---|---|
| `<path>` | <class, methods, fields> |

## 11. Open questions and assumptions

### Blocking questions

<One line per blocking question, in the marker form the analyze-bug skill
defines under "When the evidence is not enough". When nothing blocks, write the
single word `None.` and nothing else here.>

### Assumptions

- <assumption made to proceed, or "None.">

### Evidence that would settle it

<Verdict Not established only; otherwise write "Not applicable." One row per
open cause. "What it settles" names the verdict each outcome would produce.>

| Open cause | Evidence to supply | Where to get it | What it settles | If not available, capture next time |
|---|---|---|---|---|
| <cause> | <exact log lines / payload / config value> | <log source, environment, screen> | <outcome → verdict, e.g. empty → Not a defect (data); present → Defect at path:line> | <log lines or fields to add> |

## 12. Suggested code fix

The approach for the recommended option, in words, in the order of the
*Files the recommended option changes* table, naming the repo of each file.
This document becomes the story of the build run that makes the fix: the
reviewer may edit this section, and the build run follows the approach written
here, designing the exact edits against the code as it is then.

- Per file: what changes, where (method or line) and why.
- Code only for a small piece whose exact logic matters, at most about 15 lines
  per snippet. Never whole methods or classes.
- More than 8 files: describe the change per repo and component (one
  subsection each) instead of per file. The files table above stays complete.

### `<path>` (<owner/name>)

- **Change:** <what changes, where (method or line), and why, in words>
- **Code:** <a short snippet only where the exact logic matters (at most ~15 lines); otherwise "Not needed">

## 13. Acceptance criteria

One line per observable, testable result the fix must meet. AC-1 is the bug
itself no longer happening; then one per regression item that must hold. The
build run uses these as the story's acceptance criteria, as written; the
reviewer may edit, add or remove them.

Behaviour only - never a build, dependency or configuration change. When the
fix changes more than one repository, tag every criterion with its repository
right after the identifier: `- AC-1 [repo: <owner/name>]: ...`,
the analysed repository included - never "this repo".

- AC-1: <given the reproduction from section 1, the expected behaviour now happens>
- AC-2: <a behaviour from section 8 that must still hold>

## 14. Lead approval

To be filled by the reviewer. Leave as is.

| Item | Decision | Notes |
|---|---|---|
| Root cause accepted | Yes / No | |
| Fix option chosen | A / B / other | |
| Impact scope accepted | Yes / No | |
| Regression scope accepted | Yes / No | |
| Suggested code fix and acceptance criteria accepted (as edited) | Yes / No | |
| Release scope decisions made (each flagged file set to Approve or Reject) | Yes / No / Not applicable | |
| Outstanding risks or exceptions | | |

Reviewed by: <name>, <date>
