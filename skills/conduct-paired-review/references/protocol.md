# Files And Configuration

## Markdown Files

The source, numbered replies and plan are the full working context. For `claim.md`:

```text
claim-R01C.md
claim-R02A.md
claim-R03C.md
claim-RP.md
```

Reply example:

```markdown
---
model: concrete-model-id
status: reviewing
---

R-001: The operations are sequential, so three minutes plus three minutes is
six minutes. Change the stated total from five to six minutes.
```

Use `approved` only when explicitly accepting the whole current plan. Discuss
individual issues in the body when they need an answer. An approval must clearly
accept the current plan; repeating its reasoning or tasks is not required.
An existing review used as the source
keeps its original filename and contents during discussion; it need not have this
metadata and is not a dialogue turn or implicit approval.

Record new system findings in the response body with their sources and impact on
the plan. Use the current context or actual investigation for factual claims.
Say explicitly when an answer could not be established; distinguish a tentative
hypothesis from a question deferred until clarification. Identify the missing
evidence instead of inventing it. Carry decision-relevant unresolved uncertainty
into the plan. These are content requirements when applicable, not mandatory
headings. Refer to findings already recorded instead of copying them into each reply.

The author writes and updates the plan. Plan example:

```markdown
---
status: reviewing
---

# Revision plan

## Goal

Refine the original intent in [claim.md](claim.md): retain the sequential
operations and make their stated duration consistent.

## Participants

- author: codex, concrete-author-model
- critic: claude, concrete-critic-model

## Tasks

- T-001 (R-001): Replace five with six minutes in the total sentence: 3 + 3 = 6.
  Check: the total is correct and all other conditions remain unchanged.
```

Keep Goal and Participants for context and resumption. Other body sections are
optional: combine an issue and its task for a simple correction, and use separate
issue tracking when disagreements need it. Keep actual dependencies and reasons
for disputed decisions; omit empty sections and repeated approvals. The replies
record each participant's agreement, and the plan's status records its overall state.

The Goal section records either refining the original intent or improving existing
functionality, as established from the operator's prompt. State the expected
result and link the original document to be updated. If the goal is unclear,
ask the operator before starting; the file's type does not decide the goal.

For existing functionality, develop the agreed improvement steps in this plan.
`apply` transfers them to the initial review as its Accepted improvement plan,
alongside reconciled findings. Preserve the proposed changes, rationale,
dependencies and acceptance checks for the operator's later implementation.
Keep rejected issues with their reasons. Record evidence that the document was
updated under the corresponding tasks, without claiming the system was changed.

Plan statuses are `reviewing`, `agreed` (both models approve the current plan
and operator acceptance of the plan is pending), `approved` (the operator accepted),
`applied`, and `stalled`. Read `approving` in existing plans as the former
name for `agreed`. Write `agreed` when recording new consensus.
`applied` means the original document incorporates the agreed results.
Implementation described in that document requires its own authorization.
Replies and plans have no other frontmatter or hidden state. Verify approval
by reading the actual responses and current plan in
[decision order](../SKILL.md#continuing-the-discussion).

## Operator Decisions

In the first new report, reply or author-created plan, record the goal,
expected outcome, resolved participants by role and all constraints known
only from the request, including those unrelated to the current issue.
Include the review boundary and cite the project sources for relevant
restrictions, approved requirements and prior decisions. Keep this context
in the body and carry it into the plan. Leave an existing
source unchanged. A new chat must be able to recover the review even if
only the first report survives.

Record each [question](../SKILL.md#when-to-ask-the-operator) under its issue
in the report or reply that raises it, including choices still waiting to
be asked. The author keeps pending choices and dependent tasks open in the
plan under `reviewing`. Never add a turn for the operator.

For each answer, the author immediately saves a plan-only entry under
`Operator decisions`. Link it to the issue or task and include a short
turn reference such as `Recorded before R01A` or `Recorded after R02A`.
Use the last published turn at save time, or the pending opener before
turn 01. Record the question, decision, exact names, scope, conditions and
any supplied reason faithfully in English. Save partial decisions with
the rest open. Mark which decision a later one supersedes. Retain the
history even if the proposed task is dropped.

If there is no plan, the author creates the usual `*-RP.md` with `reviewing`,
Goal (including the source link), Participants and the decision. Before the
first reply, state who opens turn 01 separately from the exact model IDs.
For an existing plan, preserve unrelated content, set `reviewing` and remove
any obsolete [review record](#review-record). Leave task revisions and
assessment for regular turns. The save grants no approval and consumes no turn.

The next numbered reply records the decision and assesses its effect. The
other participant can cite it. On the author's next regular turn, reconcile
affected tasks, dependencies and acceptance checks with the saved decision.

On resume, compare the source, replies, plan and available operator messages.
Recover the pair, pending role and constraints. Reconstruct open choices
from the issues and saved decisions in the report, replies and plan.
Resume with the unresolved part of the current question, then take the
remaining questions [one at a time](../SKILL.md#when-to-ask-the-operator).
Keep decisions on distinct issues separate even with the same turn reference.
Check for direct conflicts with recorded constraints even if neither
participant raised them.
Reuse verified entries without duplication, even if no reply mentions them.
If an answer survives only in a reply or the operator's message, have the
author save it before continuing. If the answer is missing or conflicting,
clarify only the unresolved choice. Never infer an
answer from a model's proposal or approval. Reconstruct the order of decisions
and approvals using [the consensus rules](../SKILL.md#continuing-the-discussion).

## Configuration

The bundled `config.json` is a template. The repository-root
`conduct-paired-review.json` belongs to the user and is committed with that
repository. Installing or updating a skill must never replace it.

From the repository where the skill is used:

```text
python <skill>/scripts/review_files.py init
python <skill>/scripts/review_files.py update
```

`init` creates settings only when absent; repeated initialization preserves the
existing file. `update` validates the current supported format and preserves
user values. `schemaVersion` identifies the format; there is no product-version
field. Schema 1 is the first format, so no conversion currently applies. Missing
settings require `init`; invalid or unsupported settings are reported without
rewriting them. When a later schema is introduced, implement an explicit update
that preserves user choices. Configuration commands do not edit review files.

The helper discovers the enclosing Git repository, otherwise the nearest ancestor
with the skill settings or a local `.agents/skills/conduct-paired-review/SKILL.md`
installation. If neither exists, use the nearest `AGENTS.md`, then the current
directory. Nested instruction files do not override an established repository.
An optional absolute directory or `--project` selects another repository. With a
global installation, keep the working directory in the repository where the skill
is used, rather than the installation folder.

The profile lists participants, runtime, model family, capability tier and
reasoning effort, the default author and critic, and `maxStagnantTurns` (4 replies
by default).
Select exactly two distinct models. Resolve `current`, `frontier`, `predecessor`,
`family:<name>` or
`exact:<model-id>` within that participant's runtime. Tiers are `light`, `medium`,
`heavy`; efforts are `low`, `medium`, `high`, `extra` (maximum supported).

A single role override selecting the other default participant swaps the pair;
a third participant replaces only that role. Two overrides must be distinct.
Write the selected pair in the plan. Resume from that plan rather than changing
participants because the settings changed. No configuration snapshot is needed.

Schema 1 accepts two independent optional booleans:

- `includeReviewMetadataOnApply` adds review fields during application.
- `cleanOnApply` removes the replies and plan after verified application.

Both default to `false`. Reject non-booleans and duplicate
JSON keys at any level, including in the bundled template. Never add
missing options to existing settings during initialization or update.

## Review Record

Whenever both participants approve the current plan with no open issues, the
author records the outcome in the plan body regardless of
`includeReviewMetadataOnApply`.
Keep the existing Participants section with actual author and critic model IDs
verified against the approving replies and runtime identities. Add a single
section like this, substituting the actual local date of consensus and outcome:

```markdown
## Review

- Reviewed: YYYY-MM-DD
- Reviewer: conduct-paired-review
- Result: Agreed on revisions
```

For a no-change plan use `Agreed without revisions`. Preserve the record and
Participants through operator approval and application. If substantive changes
reopen the plan, reset its status to `reviewing` and remove the obsolete Review
section until renewed consensus. Never record success for incomplete or stalled
discussions. Recording the outcome alone leaves the approved content unchanged.

## Artifact Metadata

Only during explicit `apply` with `includeReviewMetadataOnApply` set to
`true`, use the reviewed artifact linked in Goal, including an initial
review or description.
Never insert metadata into code, supporting evidence, replies or unrelated
files. Respect read-only restrictions. Verify both approvals against the same
current plan before writing. Skip already applied plans.

Read the plan's Review and Participants sections and cross-check them against
the replies. For older plans recover missing values only from reliable review
evidence. If values conflict or are unavailable, stop before editing and
report the gap. Never substitute today's date or configured model defaults.

As part of applying the verified plan, the author writes exactly three fields:

- `Reviewed` copies the consensus date in `YYYY-MM-DD` format.
- `Review models` joins the author and critic model IDs in order with ` + `.
- `Reviewer` copies the exact skill name `conduct-paired-review`.

Keep Result in the plan only.

Use the existing metadata format and location, including frontmatter, a table
or labeled lines. A Markdown header under the title counts as metadata. Extend
it there using the same labels, separators and styling without adding YAML.
The three fields describe the latest applied review. Replace all three in
place on each newly applied cycle, even if the previous reviewer was a person
or a different tool. No extra confirmation is needed. Consolidate duplicates,
insert missing fields and never append review history. Preserve unrelated
metadata, formatting, implementation status and agreed text.
Never add a result field or mark work complete.

For plain text without recognizable metadata, prepend Obsidian-compatible YAML
frontmatter at the very start of the file. Put the opening `---` on line one,
substitute actual values and quote and escape the model string as YAML.
Keep the original text after the closing delimiter.

```yaml
---
Reviewed: YYYY-MM-DD
Review models: "<author-model-id> + <critic-model-id>"
Reviewer: conduct-paired-review
---
```

Reuse this block on subsequent reviews. Verify the diff and exactly one of each
field. These fields confer no approval or authorization to apply the plan.

## Filename Helper

Participants write Markdown replies; the author writes and updates the plan.
The coordinator can save their exact returned text on their behalf. The helper
handles filenames and role conflicts; it does not run the discussion or apply edits.
Its structured output goes to the caller, not to a persisted JSON dialogue file.
Here `<helper>` is the installed `scripts/review_files.py`.

```text
python <helper> files <absolute-source-path> --as-source
python <helper> files <absolute-plan-path>
python <helper> inspect-review <absolute-review-path> --author-role author
python <helper> clean <absolute-source-path> --as-source
python <helper> clean <absolute-plan-path>
python <helper> clean <source> --as-source --after-apply <plan>
```

`files` lists the exact numbered filename family and plan path without creating
anything. Ordinary safe Markdown stems retain their original spelling, including
uppercase and mixed case, in both generated names and plan-path lookup. Unsafe
or very long stems use a portable hashed name. Other file formats receive a suffix
that avoids collisions with a Markdown source of the same stem. Use returned names
consistently in replies and chat.
On Windows, another casing of an existing path uses the file's stored spelling
and the same review family. Distinct files on case-sensitive filesystems stay
separate.

If source-based lookup finds an earlier hashed family for a now-readable uppercase
stem, it returns `needs-clarification` before changing anything, even if a named
family also exists. An explicit existing plan path selects that family for
continuation. Do not merge, rename or overwrite history automatically; resolve
renaming with the operator. Once a family has been renamed consistently, lookup
from the original source finds its replies and plan under the original spelling.

Use `--as-source` for the original file, so an existing suffix such as `-RP.md`
is treated as part of its name. For a plan path, omit it. A numbered review file
used as the original source also keeps its full name; it is not stripped back to
another document. The plan's Goal identifies the original file when resuming.

Distinct originals can generate the same names. For example, `note.txt`
and `note-59700155e034.md` both use `note-59700155e034-RP.md`. The helper
compares the selected stem with sibling originals' current and earlier
uppercase names. Competing originals block source lookup, inspection and
cleanup with `needs-clarification` (exit code 2). A missing plan path cannot
select orphaned replies around this check.

An explicit existing plan selects a filename family mechanically. Before
continuing or deleting it, the coordinator must verify the Goal link and
discussion evidence identify the intended original. If evidence is missing,
ambiguous or contradictory, preserve the files and ask for clarification.

`inspect-review` reads the original review writer's role from the prompt or a
filename marker and returns the opponent as `nextRole`, the new `firstReply`
path at turn 01, and the plan path. It creates, renames and modifies nothing.
A missing or contradictory role returns `needs-clarification` (exit code 2).
After the operator answers, pass `--confirmed-role`
and `--operator-instruction` with that answer. Existing dialogue files are not
replaced. Resolve missing or inconsistent history from the actual files and user
context, not an invented session.

`clean` removes only `<stem>-R<turn>C.md`, `<stem>-R<turn>A.md` and `<stem>-RP.md`
beside the original source. Resolve that original document from the plan's Goal
and use `--as-source` to preserve its full filename, including a review suffix.
The original review is never a generated reply or a cleanup target.
Manual mode requires a separate operator `clean` command. For a verified
explicit selection, use `clean <absolute-plan-path>` without `--as-source`.
Manual cleanup with no matching files does nothing.

Automatic mode
requires explicit `apply` and [verified success](../SKILL.md#apply) in this
invocation. Use absolute paths for the source and the exact applied plan.
The plan must be a sibling with the current name or the earlier hashed
name for a portable uppercase stem. Only the selected family is removed,
even when both exist for one original. Competing originals still block
automatic cleanup. Leave the applied document and discussion intact and
report the ambiguity. Never retry in manual mode without a new operator
command. The helper checks the source, plan path, current project flag and
the saved three-line header
(`---`, `status: applied`, `---`). The coordinator verifies the actual
document update and approvals. Never infer success from the header alone.
Both modes remove the plan last so a later manual cleanup can finish after
an interruption.

The helper checks all candidates for their own plan or replies before
any deletion. It rechecks each file's identity, content and overlap just
before removal. An overlap stops cleanup with `needs-clarification` (exit
code 2). Preserve the affected source and remaining files for clarification.
These checks cannot exclude concurrent changes after the last inspection.
A later explicit cleanup covers current matches. No deletion history is kept.
