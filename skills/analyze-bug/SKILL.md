---
name: analyze-bug
description: >
  Analyses a reported bug WITHOUT fixing it. Produces one bug-analysis document
  that opens with a VERDICT (Defect / Not a defect / Not established), then:
  the symptom, the execution path, the root cause with file and line, the causes
  ruled out, fix options, an impact analysis of the recommended fix (callers,
  shared objects, data, other repositories, UI), the regression scope, what
  could not be established, the suggested code fix and acceptance criteria. Use when a developer shares a bug report, a stack
  trace or a log extract and asks why it happens, what a fix would affect, or
  for a root-cause or impact analysis; and when the harness runs its
  bug_analysis phase (analysis mode).

  EVIDENCE FIRST. Every statement about the code cites a file and line that was
  actually read. Every "nothing else uses this" names the search that showed it.

  NO GUESSING. When the evidence does not establish the root cause, the skill
  says so and asks for the specific evidence it needs. A plausible root cause
  that is wrong costs more than a question.

  NO INVENTED FIX. When the code is correct and evidence shows the cause is
  elsewhere (data, environment, config, a downstream service, or behaviour the
  requirement asks for), the verdict is Not a defect and no fix is proposed.

  NO FIX. The skill never edits source, tests, build or configuration files.
  A person reviews the analysis; the fix is made afterwards, from the approved
  document.

  In NON-INTERACTIVE / CI mode (no human to answer), the skill does NOT ask
  questions. It records each blocking gap as a `[NEEDS CLARIFICATION]:` line in
  the open questions section and writes the file. The harness halts on those
  lines.
---

# Analyze Bug Skill

Turns a bug report into a **bug-analysis document** a lead can review and
approve before any code is changed. The document answers two questions:

1. **Why does it happen?** The defect, located in the code, with the path from
   the symptom to it.
2. **What does fixing it affect?** Everything that uses the code a fix would
   change, and how each of those is verified.

Stack assumed: **Java Spring Boot / WebFlux** on the backend, **Angular** (and
Ionic) on the frontend.

The output follows `assets/bug-analysis-template.md` exactly: same sections,
same order, same headings. The method below maps onto those sections.

---

## Why this document exists

Two failures it is designed to prevent:

1. **The confident wrong cause.** A fix is written for a cause that reads well
   and is not the real one. The symptom moves or returns, and the real defect is
   still there.
2. **The missed impact.** The fix is right, and something else that used the
   changed code breaks. It is found in a later test phase, or in production.

A document that names a root cause without a traced path, or says "no other
impact" without saying what was searched, prevents neither. It is worse than no
document, because it looks like the analysis was done.

---

## What this skill never does

- **Never edits** source, test, build or configuration files. Not even an
  obvious one-line fix. The fix is *described* in the Suggested code fix
  section; it is made by the build run after review.
- **Never cites code it did not read.** No file names, line numbers, method
  names or behaviour from memory or from what such code "usually" does.
- **Never names a root cause the evidence does not support.** See "When the
  evidence is not enough".
- **Never invents a fix to fill the template.** No defensive check, extra
  validation or logging change proposed as "the fix" when the verdict is not
  Defect. See "The verdict".
- **Never fills the Lead approval section.** The reviewer does.
- **Never writes a commit id or branch name.** In the harness these are recorded
  by the harness. Outside it, ask the developer.

---

## Method — in this order

### 1. State the symptom

Expected behaviour against actual behaviour, where it shows (endpoint, screen,
job), for whom, and how often. Use the reporter's own error text, exactly.

### 2. List the evidence supplied

Every item the report and its attachments give you: stack trace, log lines,
reproduction steps, request and response samples, screenshots. For each, one
line on what it shows. Then list what is **absent** (for example: no stack
trace, no log lines around the failure, no request payload).

This list decides how far the analysis can go. Do it before reading code.

### 3. Trace the execution path

Start from the evidence, not from a guess:

- **Stack trace:** start at the top frame in this repository's own code.
- **Error text or log line:** search for the literal text to find where it is
  produced.
- **Endpoint or screen:** start at the controller / route / component and
  follow the call.

Follow the path from the entry point to the failure, one step per line, each
with `path:line`. Stop reading when the path is established; this is not a
survey of the repository.

### 4. Establish the root cause

The root cause is a specific defect in specific code: a wrong condition, a
missing null/empty check, a wrong mapping, a blocking call in a reactive chain,
a subscription that is never cleaned up, a contract the code does not follow.

It must link three things, each cited:

**symptom → execution path → defective code**

If you cannot write that chain with a citation at every link, you do not have
the root cause yet. "The service fails to handle the response correctly" is a
restatement of the symptom, not a cause.

Distinguish the **cause** from the **trigger**: the data or sequence that makes
the defect show. Name both.

### 5. Rule out the alternatives

List the other causes a competent developer would suspect for this symptom, and
for each one say why the evidence rules it out, with a citation (code or log
line). If the evidence cannot separate two causes, do not pick one: keep both
as open, and ask for the evidence that would separate them.

### 5a. Decide the verdict

Write the template's **Verdict** section now, by the rules in "The verdict"
below. Steps 6 to 8, 12 and 13 apply only to a **Defect**. For the other two
verdicts write `Not applicable — verdict is <verdict>.` in those sections,
`None.` under the files table, and fill the verdict's own items instead.

### 6. Describe the fix options

One or more options. For each:

- what changes, in words, with the **symbols it touches** (class, method,
  field, endpoint, DTO, configuration key, template);
- its trade-off;
- a short before/after snippet only where words are unclear.

Recommend one and say why. Prefer the smallest change that removes the cause.
Do not redesign.

Then list **every file the recommended option creates or edits**, tests
included, in the template's *Files the recommended option changes* table.

**Where the fix belongs.** BCBSM services are one repo per layer. When the
execution path leaves this repo (a call to another service, a shared library,
a contract) and the cause may lie there, ask for that repo: in the harness,
write `REFERENCE REPO NEEDED: <repo> — <what to check>` for each repo the path
may need, all in the first pass (you get one more pass, once). The harness
offers the repos listed in `.harness/repo_list.yaml`, up to its limit (5 by
default in analysis runs). In the second pass, follow the bug into those repos,
cite their code as `<owner/name>:path:LINE`, and decide which repo the fix
belongs in. Give every row of the files table its Repository. When more than
one repo must change, order the rows provider first and say why in the
recommendation. Each repo is fixed by its own build run, run in that repo with
this document as its story; the harness stops a build run in a repo the table
does not name.

**Contract dependencies.** After the files table, fill the *Contract
dependencies* table: one row per repository in the files table, `None` or the
`owner/name` of the repository whose new or changed contract that repository's
change needs (a consumer names its provider). Required when the fix spans more
than one repository: the harness does not publish the document without a filled
row for each, and each build run's contract check uses its own row.

**Release scope.** When the bug report has a `Release PRs:` line, the bug was
found in a release and the harness gives you the files those pull requests
changed. Prefer a fix inside those files. Where the fix must change a file
outside them (for example, the defect is in older code the release only started
calling), keep that file in the table and say in its last column why the fix
cannot stay inside the release. Do not leave a file out to look in scope: the
harness compares the table with the release itself and flags every file outside
it for the reviewer, who approves or rejects each one before the fix is built.

### 7. Analyse the impact of the recommended option

This is the part teams most often get wrong. Do it by **searching**, not by
reasoning about what probably uses the code.

For **every symbol the recommended option touches**, search the repository and
record what you find:

| Look for | How |
|---|---|
| Direct callers and usages | Search the method / class / field name |
| Interface and inheritance | Implementations of the interface, overrides of the method, subclasses |
| Injection | Where the type is injected or constructed (constructor parameters, `@Autowired`, `@Bean` methods, Angular providers) |
| Names used as text | The name as a string: JSON property names, `@Value` / configuration keys, route paths, query names, reflection, Angular templates (`.html`), selectors, i18n keys |
| Contracts | The OpenAPI file, DTOs and generated models, NgRx actions / reducers / selectors / effects, event or message payloads |
| Data | Entity mappings, repository queries, SQL or migration files that use the field or table |
| Tests | Existing tests that cover the touched code, and tests that would break |

Then write one impact item per affected thing, grouped under the template's
headings. Each item has: what is affected, where (`path:line`), why it is
affected, and **how it was found** (the search term or the reference followed).

When a search finds nothing, write that explicitly with the search term:
`Callers of OwnerMapper.toDto: none found (searched "toDto(", "OwnerMapper")`.
Never write "no impact" without the search behind it.

**Other repositories.** You can only read this repository (and any reference
repository the harness provides). If the touched code is part of a contract
others consume (an API response, a shared store, an event, a library), say so
and list it as **not verified from this repository**. Do not write "no
consumers".

### 8. Set the regression scope

For each impact item, say how it will be verified. Exactly one of:

- **Automated test (existing):** name the test class.
- **Automated test (to add):** say what it must assert.
- **Manual check:** the steps.
- **Cannot be verified today:** say why.

Include one item for the bug itself: the test that fails before the fix and
passes after it.

### 9. State the limits

What you could not establish, and why: code in another repository, runtime
data, environment configuration, timing, generated classes not in the source
tree, searches that cannot see dynamic references.

### 10. List the files and symbols relied on

Every file and symbol the root cause and the impact items rest on. A later
check compares this list with the code at the time of the fix, so be complete
and exact.

### 11. Open questions and assumptions

Blocking questions and non-blocking assumptions, kept apart. See below.

### 12. Suggested code fix

The approach for the recommended option, in words, in the order of the
*Files the recommended option changes* table: per file, what changes, where
(method or line) and why. Cite the lines you read.

- **Code only where the exact logic matters**, at most about 15 lines per
  snippet (a condition, a comparison rule, a mapping). Never whole methods or
  classes: the build run writes the code against the code as it is then, and
  long code here costs review time and tokens in every build phase.
- **Large fix (more than 8 files):** describe it per repo and component, one
  subsection each, instead of per file. The files table stays complete — it is
  what the harness checks.

This is a proposal for review, written in the document only — still never
edit the file itself.

### 13. Acceptance criteria

One `- AC-n:` line per observable, testable result. AC-1 is the bug no longer
happening, stated against the reproduction in section 1. Then one per
regression item in section 8 that must hold. No template text left in.

**Behaviour only.** An AC says what the system does, observably: a value
returned, a record stored, an error shown, an existing test still passing. It
never asks for a build, dependency or configuration change ("module X gets
JUnit 5 support", "add mockito-core to build.gradle"). Such a change, when it
is really needed, belongs in section 12 with its evidence — and the build run
may not be allowed to make it, so the reviewer decides. OP014-41576: AC-7 asked
for JUnit/Mockito lines in `mpa-data/build.gradle`; the module's tests already
ran on the root build's `subprojects` block, and the build run halted on a
change nobody needed.

**Check inherited build configuration before proposing any build change.** A
module's own build file is rarely the whole story: Gradle root `subprojects` /
`allprojects` blocks and convention plugins, Maven parent POMs and
`dependencyManagement` supply test dependencies and test-runner set-up to every
module. Read them, cite the lines, and propose no change when the module's
tests already have what they need. Never copy another module's build block
"to match" without that evidence.

**Tag every criterion with its repository when the fix spans more than one.**
When the files table (section 12's recommended option) has more than one
Repository, the same document becomes the story for each repository's build
run, and each run checks only its own criteria. Write the repository right
after the identifier, using the name from the files table:

```
- AC-1 [repo: BCBSM/dx_mbp-membership-service]: For a contract with two members ...
- AC-2 [repo: BCBSM/dx_mpa-harness]: On the legacy overlay path, the same twins get ...
```

**Name every repository, this one included.** Write `owner/name` in every
Repository column, `[repo: ...]` tag and heading - never "this repo". The
document is copied to the other repositories, where "this repo" would mean
another one. The harness gives this repository's name in its prompt; in the IDE
take it from `git remote get-url origin`.

Every AC gets one tag — split a criterion that needs both repositories into one
per repository. A criterion with no tag is treated as belonging to whichever
repository runs the story, so in a multi-repo document leave none untagged.
A single-repository fix needs no tags.

**Why these two sections matter.** In the harness, the reviewed document is
the story of the build run that makes the fix. The build run makes the change
in section 12 and checks the criteria in section 13, as the reviewer left them.
The harness does not publish a document missing either section, and does not
start a build from one whose criteria still hold template text.

---

## The verdict

Every document opens with one of three verdicts. Decide it from the evidence,
in this order:

1. Does the evidence show the failing path? No → **Not established**.
2. Is the code wrong for valid input in a correct environment? Yes → **Defect**.
3. Does supplied evidence prove the input, environment, configuration or a
   downstream service is wrong — or that the behaviour is what the
   requirement asks for? Yes → **Not a defect**.
4. Anything short of proof either way → **Not established**.

| Verdict | Write it when | Required in the document |
|---|---|---|
| **Defect** | The code is wrong for valid input. | Root cause chain symptom → path → defective line, each link cited; fix options, files table, impact, regression, suggested fix, acceptance criteria. |
| **Not a defect** | The code is correct, **and** supplied evidence proves the cause is outside it. | `Reason:` exactly one of `data`, `environment`, `config`, `downstream service`, `as designed`. The code cited as handling the reported input correctly, plus the outside evidence: the log line, the payload field, the configuration value, or — for `as designed` — the requirement or AC that defines the behaviour. Who owns the next step. Files table `None.`; no fix, no acceptance criteria. |
| **Not established** | The evidence cannot decide. | Root cause section: the paths checked (cited), "No defect found in the paths above", every cause still open (code causes included) and why the evidence cannot decide. The **Evidence that would settle it** table. Files table `None.`; no fix, no acceptance criteria. |

**Rules that decide the hard cases**

- **Code that only reads as correct is not "Not a defect".** Without outside
  evidence the verdict is Not established. "Not a defect" needs proof that the
  cause is elsewhere, just as "Defect" needs proof that the code is wrong.
- **Not established is not a finding that the code is correct.** Say exactly
  which paths were checked. A code cause outside them, or one that only certain
  data triggers, is still open: list it.
- **Bad data the code should have handled is a Defect.** If the contract
  (OpenAPI, DTO, requirement) allows the value — a nullable field, an empty
  list — and the code fails on it, the code is wrong. If the contract forbids
  the value, it is Not a defect (data). The contract decides; cite it.
- **Configuration.** A wrong value in one environment, with the repository's
  value correct → Not a defect (config). A wrong default in the repository →
  Defect.
- **"Cannot reproduce" is Not established.** This skill does not run the code.
  Ask for the evidence that the failure happens (exact data, timestamp,
  environment, version).
- **Two causes fit → Not established.** Never pick the likelier one.

**The Evidence that would settle it table** (Not established only). One row per
open cause:

- **Evidence to supply** — specific: "the ERROR log lines for the failing
  GET /owners/{id} request", "the request payload", "the value of
  `client.timeout` in UAT". Never "more information".
- **Where to get it** — the log source, environment or screen.
- **What it settles** — the verdict each outcome produces: "empty `lastName` →
  Not a defect (data); present → Defect at `OwnerMapper.java:12`".
- **If not available** — what to capture the next time it happens (log lines to
  add, fields to record).

---

## Evidence rules

- Cite as `repo/relative/path.ext:LINE` (or `:START-END`). One citation per
  claim about the code.
- Quote log lines and error text exactly.
- Cite only what you read in this session. If you did not open the file, you
  cannot cite it.
- "None found" always carries the search term.
- Never copy real personal or health data from logs or test resources into the
  document. Refer to the field, not the value.

---

## When the evidence is not enough

Do not guess. The analysis is blocked when any of these holds:

- The report has no stack trace, no log lines and no reproduction steps, and
  reading the code does not show a defect that produces the symptom.
- The bug depends on **data** you cannot see (a specific record, a payload).
- The bug depends on **environment or configuration** not in the repository.
- The bug depends on **timing or concurrency** (intermittent, load-related) and
  the code path does not show a definite race or leak.
- Two or more causes fit and the evidence cannot separate them.
- The failing path leaves this repository before the failure.

The verdict is then **Not established**. Fill the *Evidence that would settle
it* table (see "The verdict"), and write each blocking gap as one line in the
open questions section:

```
[NEEDS CLARIFICATION]: <the specific evidence or answer needed, and what it would settle>
```

A good question names the exact thing to supply:

- Good: `[NEEDS CLARIFICATION]: the stack trace or the ERROR log lines for the failing GET /owners/{id} request — needed to tell a mapping fault from a downstream timeout`
- Bad: `[NEEDS CLARIFICATION]: more information is needed`

Still fill every section you can. Where a section depends on the missing
evidence, write what is known and that the rest is blocked by the question. In
the Root cause section write "Not established" and the candidate causes, not a
chosen one.

**When nothing blocks**, write `None.` under blocking questions and do not use
the `[NEEDS CLARIFICATION]` marker anywhere in the document.

Assumptions that do not block (for example, "assumed the production
configuration matches `application.yml`") go under Assumptions, plainly stated.

### Interactive mode (IDE chat)

Ask the developer the blocking questions, one at a time, and continue when they
answer. Record each answer in the document. If the developer cannot supply the
evidence, write the document in its **final form** (below).

### Non-interactive / CI mode (the harness)

Ask nothing. Write the `[NEEDS CLARIFICATION]:` lines and write the file. The
harness halts on them and the reporter adds the evidence to the bug report.

### Final form of Not established

When the evidence cannot be supplied — the bug report has a line
`Evidence unavailable: <what, and why>`, the developer says so in the IDE, or
the harness says the clarification-round limit is reached — do not ask again.
Write the verdict **Not established**, `None.` under blocking questions, no
`[NEEDS CLARIFICATION]` line anywhere, and every open item in the *Evidence that
would settle it* table, including what to capture next time. The document is
published for the lead to decide: close the bug, raise a story for the extra
logging, or keep it open. A Defect or Not a defect verdict still needs its full
proof; the final form never lowers that bar.

---

## Banned phrases

These must not appear in the root cause, impact or regression sections. Each
hides missing work.

| Banned | Replace with |
|---|---|
| "may affect other areas" / "could impact related functionality" | The named area, with `path:line`, or "none found" with the search term |
| "should be tested thoroughly" / "regression test all flows" | The specific tests and manual checks |
| "likely" / "probably" / "seems to" in the Root cause section | The citation that makes it certain, or a blocking question |
| "no impact" / "no other callers" without a search term | "none found (searched …)" |
| "handles it incorrectly" / "does not work properly" | The exact wrong behaviour: input, what the code does, what it should do |

---

## Stack notes

**Spring Boot / WebFlux**

- A stack trace through reactive operators often hides the caller. Find the
  assembly point: the method that builds the `Mono` / `Flux`.
- Check for `.block()`, `.subscribe()` inside a chain, swallowed errors
  (`onErrorResume` returning empty), and missing `switchIfEmpty`.
- Injection hides callers from a name search. Search the **type** name and the
  interface it implements.
- Generated classes (OpenAPI models, MapStruct implementations) may not be in
  the source tree. Trace to the source they are generated from (the OpenAPI
  file, the mapper interface) and say so.
- A changed DTO or response field is a contract change: list the OpenAPI file
  and treat consumers as not verified from this repository.

**Angular / Ionic**

- Template bindings do not show in a TypeScript search. Search `.html` files for
  the property, method, selector and pipe names.
- NgRx: a changed action, state shape or selector affects every reducer, effect
  and component that uses it. Search each by name.
- Check subscriptions without teardown, `async` pipe misuse, and change
  detection (`OnPush`) when the symptom is "the screen does not update".
- Routes, guards and lazy-loaded modules reference components by name or path.
- Shared services and stores consumed by other microfrontends are contracts:
  treat consumers as not verified from this repository.

---

## Preflight — before writing the file

- [ ] Every section of the template is present, in order, with its heading.
- [ ] The Verdict section states exactly one of Defect / Not a defect / Not
      established, decided by the rules in "The verdict".
- [ ] Not a defect: a `Reason:` from the list, the code cited as correct AND
      the outside evidence cited; files table `None.`; no invented fix.
- [ ] Not established: paths checked, open causes (code ones included), and a
      filled *Evidence that would settle it* table; files table `None.`.
- [ ] Steps 6–8, 12 and 13 filled only for a Defect; otherwise
      `Not applicable — verdict is <verdict>.`
- [ ] Defect: root cause links symptom → path → defect, with a citation at each link.
- [ ] Every citation is to a file read in this session.
- [ ] Every symbol the recommended fix touches has an impact entry or an
      explicit "none found (searched …)".
- [ ] Every impact item has a regression item with a verification method.
- [ ] Contract surfaces are listed with consumers marked "not verified from
      this repository".
- [ ] No banned phrase.
- [ ] Blocking questions use the exact `[NEEDS CLARIFICATION]:` form, or the
      section says `None.` and the marker appears nowhere.
- [ ] *Files the recommended option changes* lists every file the fix creates
      or edits (or says `None.`), each path in backticks, repository-relative;
      a file outside the release says why.
- [ ] Contract dependencies: one filled row per repository in the files table
      (None, or the provider's owner/name).
- [ ] Suggested code fix covers every file in the files table (or, over 8
      files, every repo and component), in words; any code snippet is short
      (about 15 lines at most) and only where exact logic matters.
- [ ] Acceptance criteria: AC-1 is the bug itself; each line is testable; no
      template text.
- [ ] No AC asks for a build, dependency or configuration change; any build
      change proposed in section 12 cites the inherited build configuration
      (root `subprojects`/`allprojects`, parent POM) that shows it is needed.
- [ ] Multi-repository fix: every AC carries `[repo: <name>]` with a name from
      the files table, and each repository has at least one AC.
- [ ] No tag, table cell or heading says "this repo"; each names `owner/name`.
- [ ] Lead approval section left unfilled; no release scope section written.
- [ ] No source, test, build or configuration file was edited.

## Output

- **In the harness:** write the single file the harness names. Nothing else.
- **In the IDE:** write `stories/<story-id>/<story-id>-analysis.md`, where
  `<story-id>` is the bug's tracker id. Ask for the id if it was not given.
