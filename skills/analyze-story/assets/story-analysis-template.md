# Story analysis — <story id>: <one-line title>

<!--
TEMPLATE RULES
- Keep every section, in this order, with these headings.
- Cite code as path.ext:LINE, or <owner/name>:path.ext:LINE in another repo.
  Cite only files that were read.
- "None found" always names what was searched.
- Do not write a commit id, branch, build order or release scope section: the
  harness writes them when it publishes this document.
- Remove these comment blocks and all <placeholder> text from the output.
-->

## 1. Story summary

- **What the story asks:** <in one or two sentences>
- **For whom:** <role / which members>
- **Where it shows:** <screen / endpoint / job>
- **Story acceptance criteria:** <each, briefly, numbered as in the story>

## 2. Inputs supplied

| Input | What it shows | Story criterion |
|---|---|---|
| <story text / design image / HTML prototype / contract file> | <one line> | <n> |

**Not supplied:** <what is absent and would have helped, or "Nothing missing">

## 3. How it works today

From the entry point to where the data comes from, one step per line.

1. `<path:line>` — <what happens here>
2. `<owner/name>:<path:line>` — <what happens here>

## 4. Repositories that change

| Repository | What it delivers for this story | Evidence |
|---|---|---|
| <owner/name or this repo> | <its part> | `<path:line>` |

## 5. Alternatives ruled out

| Other place the change could go | Ruled out because | Evidence |
|---|---|---|
| <place> | <reason> | `<path:line>` |

## 6. Implementation options

### Option A — <short name> (recommended)

- **Change:** <what changes, in words, per repository>
- **Symbols touched:** <class.method, field, endpoint, DTO, store, template>
- **Trade-off:** <what this option costs or risks>

### Option B — <short name>

- **Change:** <...>
- **Symbols touched:** <...>
- **Trade-off:** <...>

**Recommendation:** <which option and why; why the repositories are ordered as below>

### Files the recommended option changes

Every file the recommended option creates or edits, tests included, one row
each, ordered by repository: provider before consumer. If the story changes no
file, write the single line `None.` instead of the table.

| Repository | File | Change | Why this file must change |
|---|---|---|---|
| <owner/name or this repo> | `<path>` | <new / edit: what changes> | <reason> |

### Contract dependencies

One row per repository in the files table — required even for one. Write None,
or the owner/name of the repository whose new or changed contract (API, DTO,
OpenAPI file, NgRx store) this repository's change needs. The harness derives
the build order from these rows.

| Repository | Requires a new or changed contract from |
|---|---|
| <owner/name or this repo> | <None, or owner/name of the provider> |

## 7. Impact analysis (recommended option)

### 7.1 Callers and usages

| Symbol touched | Used by | Location | Why affected | How found |
|---|---|---|---|---|
| <symbol> | <caller> | `<path:line>` | <reason> | <search term> |

### 7.2 Contracts and shared objects

| Object | Change | Location | Consumers |
|---|---|---|---|
| <API field / DTO / store / event> | <what changes> | `<path:line>` | <consumers seen; others "not verified from the repositories read"> |

### 7.3 Data

<items, or "None found (searched ...)">

### 7.4 User interface

<screens, templates, messages, routes; or "None found (searched ...)">

### 7.5 Other repositories

<consumers outside the repositories read: "Not verified from the repositories
read", or "No contract surface is touched.">

## 8. Regression scope

| # | What to verify | Repository | Covers | Method | Detail |
|---|---|---|---|---|---|
| 1 | <story criterion n> | <repository> | Story AC <n> | Automated test (to add) / Manual check | <what it asserts, or steps> |
| 2 | <behaviour that must still hold> | <repository> | <7.x item> | Automated test (existing) / Manual check / Cannot be verified today | <test class, steps, or why not> |

## 9. Evidence limitations

- <limit>

## 10. Files and symbols relied on

| Repository | File | Symbols |
|---|---|---|
| <repository> | `<path>` | <class, methods, fields> |

## 11. Open questions and assumptions

### Blocking questions

<One line per blocking question, in the marker form the analyze-story skill
defines under "When the story is not enough". When nothing blocks, write the
single word `None.` and nothing else here.>

### Assumptions

- <assumption made to proceed, or "None.">

## 12. Suggested implementation

The approach for the recommended option, per repository in build order, then
per file. This document becomes the story of each repository's build run: the
reviewer may edit this section, and each build run follows its own
repository's part.

### <repository>

#### `<path>`

- **Change:** <what changes, where, and why, in words>
- **Code:** <a short snippet only where the exact logic matters (at most ~15 lines); otherwise "Not needed">

## 13. Acceptance criteria

One line per observable, testable result, each tagged with the ONE repository
that delivers it. Every story criterion is covered; every repository has at
least one. Behaviour only.

- AC-1 [repo: <repository>]: <observable result>
- AC-2 [repo: <repository>]: <observable result>

## 14. Lead approval

To be filled by the reviewer. Leave as is.

| Item | Decision | Notes |
|---|---|---|
| Repositories accepted (none missing, none extra) | Yes / No | |
| Implementation option chosen | A / B / other | |
| Contract dependencies and build order accepted | Yes / No | |
| Impact and regression scope accepted | Yes / No | |
| Suggested implementation and acceptance criteria accepted (as edited) | Yes / No | |
| Release scope decisions made (each flagged file set to Approve or Reject) | Yes / No / Not applicable | |
| Outstanding risks or exceptions | | |

Reviewed by: <name>, <date>
