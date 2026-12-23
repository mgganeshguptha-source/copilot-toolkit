---
name: analyze-story
description: >
  Analyses a feature story WITHOUT building it, when the story may need changes
  in more than one repository (a frontend and its backend, several backend
  layers). Produces one story-analysis document: what the story asks, how the
  code works today, which repositories must change and why, implementation
  options, every file each repository changes, the contract each repository
  needs from another, the impact and regression scope, the suggested
  implementation per repository, and acceptance criteria tagged with the
  repository that delivers each. Use when a developer asks which repos a story
  touches, how to split a story across repos, or for an impact analysis of a
  story; and when the harness runs its bug_analysis phase with
  mode: story-analysis.

  EVIDENCE FIRST. Every statement about the code cites a file and line that was
  actually read. Every "nothing else uses this" names the search that showed it.

  NO GUESSING. When the story leaves a decision open (where data comes from, a
  business rule, which design applies) and the code does not settle it, the
  skill asks instead of choosing.

  NO CODE. The skill never edits source, tests, build or configuration files.
  Each repository is changed by its own build run, from the approved document.

  In NON-INTERACTIVE / CI mode (no human to answer), the skill does NOT ask
  questions. It records each blocking gap as a `[NEEDS CLARIFICATION]:` line in
  the open questions section and writes the file. The harness halts on those
  lines.
---

# Analyze Story Skill

Turns one feature story into a **story-analysis document** a lead can review
before any code is written. The document becomes the build story of **every
repository it names**: each repository's build run makes only its own rows and
checks only its own acceptance criteria. It answers three questions:

1. **Where does each change belong?** The repositories the story touches, and
   the files in each.
2. **In what order?** Which repository provides a contract (API, DTO, store)
   another one needs.
3. **What does each change affect?** Everything that uses the code a change
   would touch, and how each is verified.

Stack assumed: **Java Spring Boot / WebFlux** on the backend, **Angular** (and
Ionic) on the frontend. Services are one repository per layer.

The output follows `assets/story-analysis-template.md` exactly: same sections,
same order, same headings. The method below maps onto those sections.

---

## Why this document exists

Three failures it is designed to prevent:

1. **The missed repository.** The frontend is built, and the field it needs
   from the backend does not exist. Found in integration testing.
2. **The wrong order.** A consumer is built against a contract that is not
   there yet, and guesses its shape (defensive code that accepts two shapes).
3. **The missed impact.** A changed API field or shared store breaks another
   screen or service.

A document that lists repositories without the code that shows why each one
changes, or says "no other impact" without the search behind it, prevents none
of these.

---

## What this skill never does

- **Never edits** source, test, build or configuration files.
- **Never cites code it did not read.**
- **Never invents a data source.** If the story needs a value (for example
  "member has prescription coverage") and you cannot find where it comes from
  today, that is a blocking question, not an assumption.
- **Never puts a change in one repository to stand in for another** (for
  example, hard-coding in the frontend a value the backend should return).
- **Never writes a build order, commit id or branch name.** The harness derives
  the build order from the Contract dependencies table and records the source.
- **Never fills the Lead approval section.**

---

## Method — in this order

### 1. Summarise the story

What the story asks, for whom, and where it shows (screen, endpoint, job). List
its acceptance criteria in its own words; every one must be covered by section
13.

### 2. List the inputs supplied

The story text and each attachment (design image, HTML prototype, contract
file), one line on what each shows and which criterion it belongs to. Then
what is **absent** (for example: no data source named for a condition, no
prototype for a state).

### 3. Trace how it works today

From the entry point the story names (route, component, controller) follow the
code to where the data it needs comes from. One step per line, each with
`path:line`. When the path leaves this repository (an HTTP client, a shared
library, a store fed by another frontend), note the repository it goes to.

### 4. Decide which repositories change

For each repository, one row in the template's *Repositories* table: what part
of the story it delivers and the code that shows it belongs there.

**Other repositories.** When the path leaves this repository, ask for that
repository: in the harness, write `REFERENCE REPO NEEDED: <repo> — <what to
check>` for every repository the story may touch, all in the first pass (you
get one more pass, once). The harness offers the repositories in
`.harness/repo_list.yaml`. In the second pass, read them, cite their code as
`<owner/name>:path:LINE`, and decide where each change belongs.

If a needed repository is not offered, say so in section 9 and raise a blocking
question: a story split that misses a repository is worse than a halt.

### 5. Rule out the alternatives

Where a change could live in more than one place (format a value in the API or
in the UI; read a flag from an existing endpoint or add a new one), list each
place and why the evidence points to the chosen one.

### 6. Describe the implementation options

One or more options. For each: what changes, the **symbols it touches**, its
trade-off. Recommend one and say why. Prefer reusing an existing endpoint,
component or store over adding one. Do not redesign.

Then list **every file the recommended option creates or edits**, tests
included, in the *Files the recommended option changes* table, with its
Repository. Order the rows by repository, **provider before consumer**.

**Contract dependencies.** One row per repository in the files table — even
when only one repository changes: `None`, or the `owner/name` of the repository
whose new or changed contract that repository's change needs (a consumer names
its provider). The harness does not publish the document without a filled row
for each, derives the build order from these rows, and each build run's
contract check uses its own row.

**Release scope.** When the story has a `Release PRs:` line, prefer files the
release already changes; for a file outside them, say why in the last column.
The harness flags such files for the reviewer.

### 7. Analyse the impact of the recommended option

For **every symbol the recommended option touches**, search and record what you
find — callers, implementations, injection, names used as text (JSON
properties, templates, routes, i18n keys), contracts (OpenAPI, DTOs, NgRx
actions/selectors), data, tests. One item per affected thing with where, why
and **how it was found**. "None found" always carries the search term.

A changed response, DTO or store is a contract: list the consumers you can see,
and mark others "not verified from the repositories read".

### 8. Set the regression scope

For each impact item and each story criterion: how it will be verified —
Automated test (existing / to add), Manual check, or Cannot be verified today.
Say which repository each check runs in. A repository set to `unit_tests: none`
gets manual checks, as the harness tells you.

### 9. State the limits

What could not be established: repositories not offered or not read, runtime
data, environment, SSO targets that cannot be tested from code.

### 10. List the files and symbols relied on

Every file and symbol (with its repository) sections 3 to 7 rest on.

### 11. Open questions and assumptions

Blocking questions and non-blocking assumptions, kept apart. See below.

### 12. Suggested implementation

The approach for the recommended option, **per repository in build order**,
then per file: what changes, where and why. Code only where the exact logic
matters (at most about 15 lines per snippet). More than 8 files: describe per
repository and component instead; the files table stays complete.

### 13. Acceptance criteria

One `- AC-n [repo: <owner/name>]:` line per observable, testable result.
**Every criterion carries exactly one repository tag**, using a name from the
files table; split a criterion that needs two repositories into one per
repository (for example the API returns the flag / the screen shows the banner
when the flag is true). Every repository gets at least one criterion. Every
acceptance criterion of the story is covered. Behaviour only — never a build,
dependency or configuration change.

```
- AC-1 [repo: BCBSM/dx_mpa]: The eligibility response carries rxCoverage=true for a member with prescription coverage.
- AC-2 [repo: BCBSM/dx_mpa_responsive]: A member with prescription coverage sees the Rx banner on the Referrals & Prior Auth page.
```

**Name every repository, this one included.** Write `owner/name` in every
Repository column, `[repo: ...]` tag and heading - never "this repo". The
document is copied to the other repositories, where "this repo" would mean
another one. The harness gives this repository's name in its prompt; in the IDE
take it from `git remote get-url origin`.

---

## Evidence rules

- Cite as `path.ext:LINE`, or `<owner/name>:path.ext:LINE` in another
  repository. One citation per claim about the code.
- Cite only what you read in this session.
- "None found" always carries the search term.
- Never copy real personal or health data from code, logs or test resources.

---

## When the story is not enough

Do not guess. The analysis is blocked when any of these holds:

- The story needs a value or condition and neither the story nor the code shows
  where it comes from.
- A business rule (who sees what, when) is stated ambiguously and the code does
  not settle it.
- Two designs or prototypes conflict.
- The story needs a repository the harness does not offer.
- Two places fit a change and the evidence cannot choose (and the choice
  changes which repository is built).

Write each as one line in the open questions section:

```
[NEEDS CLARIFICATION]: <the specific answer needed, and what it decides>
```

- Good: `[NEEDS CLARIFICATION]: which field of which API tells that a member has prescription coverage — decides whether dx_mpa must change`
- Bad: `[NEEDS CLARIFICATION]: more details needed`

Still fill every section you can. **When nothing blocks**, write `None.` and do
not use the marker anywhere in the document. Non-blocking assumptions go under
Assumptions.

### Interactive mode (IDE chat)

Ask the developer the blocking questions, one at a time, and record the
answers in the document.

### Non-interactive / CI mode (the harness)

Ask nothing. Write the `[NEEDS CLARIFICATION]:` lines and write the file.

---

## Banned phrases

| Banned | Replace with |
|---|---|
| "may require backend changes" | The repository, the file and the code that shows it, or a blocking question |
| "may affect other areas" | The named area with `path:line`, or "none found" with the search term |
| "should be tested thoroughly" | The specific tests and manual checks, per repository |
| "no impact" without a search term | "none found (searched …)" |

---

## Stack notes

**Angular / Ionic.** Data reaches a component through a service, an NgRx
selector or a route resolver: follow it to the HTTP call and its URL to find
the owning backend. Template bindings do not show in a TypeScript search —
search `.html` files. Shared stores and services used by other microfrontends
are contracts.

**Spring Boot / WebFlux.** A new response field means the OpenAPI file, the DTO
and its mapper; generated classes may not be in the source tree — trace to the
OpenAPI file or mapper interface. A downstream WebClient call names the next
repository.

**SSO and external links.** Find the existing SSO service or link builder and
reuse it; a plain hard-coded URL is a finding to raise, not a solution.

---

## Preflight — before writing the file

- [ ] Every section of the template is present, in order, with its heading.
- [ ] Every story acceptance criterion is covered by at least one AC.
- [ ] Every repository in the files table has a row in Repositories, a row in
      Contract dependencies and at least one AC.
- [ ] Every AC carries exactly one `[repo: <name>]` tag from the files table.
- [ ] No tag, table cell or heading says "this repo"; each names `owner/name`.
- [ ] Files table rows ordered provider before consumer, each path in
      backticks, repository-relative.
- [ ] Every citation is to a file read in this session.
- [ ] Every touched symbol has an impact entry or "none found (searched …)".
- [ ] No banned phrase. No build order, commit id or branch written.
- [ ] Blocking questions use the exact marker form, or `None.` and no marker.
- [ ] Lead approval left unfilled. No source, test, build or configuration file
      edited.

## Output

- **In the harness:** write the single file the harness names. Nothing else.
- **In the IDE:** write `stories/<story-id>/<story-id>-analysis.md`.
