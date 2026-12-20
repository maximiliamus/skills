# Runtime Execution

The initiating agent passes turns and materials between two independent participants.
It does not assess or rewrite their responses, request shorter answers or maintain
the plan. The author maintains the plan; the critic critically reviews it.
Resolve concrete
model identities from runtime metadata or a documented dispatch contract, not a
model's self-description. Labels such as Codex or Claude are not model IDs.
Never silently substitute a model or have one model impersonate both roles.

The coordinator launches each independent participant in its configured runtime
and explicitly sets the working directory to the root of the repository that
owns the source document. Set it in the runtime call or the process launcher.
For an initial review without a source file, use the root of the repository
whose functionality is under review.

Give each participant the review goal and the original document's path
when available. On start and resume, give both models the same
[review boundaries](../SKILL.md#start-or-resume), applicable rules,
approved requirements, prior decisions and their sources. Distinguish the
changes under review from earlier work supplied only for context. Include
this guidance in the critic's initial investigation even without a source.
On later turns, also pass the current plan when it exists, the latest opponent
reply and earlier discussion records. Give both participants their roles and the
[dialogue rules](../SKILL.md#dialogue), including how to report project rule
violations and [when to ask the operator](../SKILL.md#when-to-ask-the-operator).
Include rule citations, violations and concrete corrections from the first
draft of each finding and plan task. Give both models the
[initial context](protocol.md#operator-decisions) to preserve, including
for the initial report or a plan created before turn 01.
On every critic dispatch, including the initial investigation and
resumed turns, explicitly include the [simplicity criterion](../SKILL.md#dialogue).
Include the plan format when the author needs to create or update the plan.
Use the client's dedicated agent or system-instruction channel for this role
when available, while preserving its tool permissions and approval settings.

Use the runtime's native file-reading and search tools as the primary way to
explore the repository. Each participant independently chooses which files and
evidence to inspect within that repository and the effective permissions. The
coordinator may suggest starting paths for that investigation. Check ordinary
repository read access separately from permission to execute shell commands.

Do not add output-length targets or demand a fixed report structure. Each
participant writes its own response without a coordinator editing cycle.
On resumption, reconstruct context from the Markdown files and retain the
participants listed in the plan. Include discoveries recorded in earlier
replies so that the turn can proceed without surviving private model context.
Before passing the turn, each participant must record new significant findings,
source locations, observed check results and implications in its reply. Later
turns can cite them. If the context and investigation do not establish an answer,
report that limitation, label any hypothesis, or defer the question until
clarification.
Do not fill missing evidence with invented facts or claim unperformed checks.
No separate transport or session record is required.

## Dispatch

Use native subagents when the dispatch supports an explicit working directory,
both selected concrete models and repeated turns. Spawn two independent contexts
and keep only one turn outstanding.
Do not create visible user-owned chats to implement internal participants.

For a regular author turn, validate delivery, save and read back the complete
updated plan before publishing the numbered reply. Verify it matches the
author's delivery and preserves recorded decisions. If interrupted, inspect
both files. Before publication, keep the same author turn pending even if
the plan was saved. Supply that draft on retry. It grants no approval.
After both outputs are verified, resume after the published reply without
repeating it. If a published reply conflicts with the surviving plan, preserve
it and stop for reconciliation by the participants before counting approvals
or passing control. The coordinator never reconstructs missing author text.

Check for operator questions after each delivery, including the initial report,
and before resuming. The coordinator alone asks the operator and enforces
the [pause](../SKILL.md#when-to-ask-the-operator). If an answer arrives
during explicitly requested independent work, finish handling that delivery
first. Never run concurrent plan writes. Before another regular turn,
dispatch the same author for the [plan-only save](protocol.md#operator-decisions)
using the same repository and delivery checks. Accept the saved plan or
the author's exact plan text for the coordinator to save, without a reply.

Read back the plan. Verify the complete entry and turn reference, `reviewing`
status, intact context and unrelated content, and removal of any obsolete
Review record. On interruption inspect the file before retrying. Reuse a
verified save. If incomplete or uncertain, report the blocker and suspend
regular dispatch until the author recovers it. Pass the question and exact
answer to both models separately from their unchanged messages, using the
saved account if the original answer is unavailable. Restore the pending
turn, open issues and stagnation count from the files.

When another installed client is required, inspect its help and supported
non-interactive interface. Preserve the user's sandbox and approval settings.
Do not install clients, supply credentials or enable permission-bypass options
merely to complete a discussion. A missing client or unavailable model is a
specific limitation to report.

Where supported, the general call shapes are:

```text
codex exec --model <concrete-id> --sandbox read-only --json -
claude --print --model <concrete-id> --output-format stream-json --verbose
agy --print <prompt> --model <id> --mode plan --sandbox --output-format stream-json
```

Use stdin or structured arguments for prompts. Check actual model identity,
terminal completion, errors, permission denials and a nonempty result.
Exit code zero or a success label alone does not establish delivery. Only
regular dialogue turns produce numbered Markdown replies. Keep transport
JSON out of the review files. An empty response or a blocked attempt creates no
reply, approval or turn advance, and does not count toward stagnation. Preserve
published files and report the actual blocker. Retry the same pending turn only
after addressing its cause within the authorized scope; stop if it recurs.
These are transport checks, not a review or rewrite of the participant's content.

During review, both participants read evidence and author responses. At
consensus the author records the outcome in the plan only. On explicit
`apply`, the author updates the original and includes
[artifact metadata](protocol.md#artifact-metadata) if enabled.

For existing functionality, transfer the agreed steps into
the initial review as its accepted improvement plan; leave implementation to the
operator's own workflow. The coordinator retains replies and plan unless the
operator requests `clean` or `cleanOnApply` enables
[automatic cleanup](../SKILL.md#apply) after a verified document update.

## Antigravity

Antigravity uses its own `agy` client, not Gemini CLI. Select a Gemini model inside
that client with `family:gemini`, inspect available model IDs and pin the selected
model in the plan. Inspect `agy --version`, `agy --help` and `agy models` before
dispatch; a backend runtime version may differ from the CLI version. Verify
supported flags locally rather than assuming current web examples fit the installed
client. Never substitute `gemini` for `agy` silently.

Use `--print-timeout 15m` for each Antigravity turn by default. Honor a
different limit requested by the operator. Allow the CLI to report its
terminal result before the coordinator's outer deadline. Treat a timeout
or partial output as a failed attempt and keep the same turn pending.

### Native Repository Access

Check effective native read access before a headless turn. Use native tools such
as `read_file` and the runtime's search tools for independent repository
investigation. Preserve the existing allow, deny and ask rules. A matching Deny
takes precedence over Ask, and Ask takes precedence over Allow.

When a grant is needed for authorized evidence and local help supports
`--settings`, use a session-only override with concrete `read_file(<path>)`
entries. Verify how permission arrays are applied before using an override. Keep
review-specific grants out of global settings and the skill configuration. If
session overrides are unavailable, use access already allowed by the runtime.

If direct access is unavailable, supply necessary text through stdin only when
the participant is authorized to receive it and the access rules allow it.
With `--input-format stream-json`, send user events, use
`--output-format stream-json` and consume the terminal result. If evidence needed
for independent review remains unavailable, report the limitation and stop.

### Shell Permissions In Headless Mode

Every shell command requires effective execution permission, including commands
that only read or list files. The repository working directory, `--add-dir`,
`--mode plan` and `--sandbox` do not by themselves grant command permission.
Keep planning mode, the sandbox and the active allow, deny and ask rules. Keep
`--mode plan` separate from `--disable-slash-commands` when the client warns that
using both disables planning. In headless request-review mode, an action that
requires approval cannot wait for interactive approval.

Use a shell operation only if it is already authorized and you have verified
that the invocation matches a narrow permission rule. If execution permission is
unavailable, use permitted native tools for the investigation. Respect explicit
denials, and never bypass permissions or add broad or persistent grants such as
`command(*)`, a whole-shell rule or an unrestricted command prefix.

### Turn Validation

Prefer streaming output to inspect tool errors as well as the terminal result.
Check `tool_info.error`, the final envelope's `response`, `error` and
`denied_actions`, and stderr. Treat nonempty `denied_actions` or an explicit
permission denial in a tool error or stderr as a blocked attempt, even when
Antigravity exits zero, reports `SUCCESS` and returns response text. A blocked
attempt or a blank response leaves the turn pending under the dispatch rules.
Report the denial and retry the same turn through a permitted route when one
exists. Accept the reply only after a permitted retry passes the dispatch checks.

When an existing participant context can be addressed safely, use it; otherwise
supply the Markdown history to a new context on the same model. Do not use a generic
continue option that might attach to an unrelated conversation. A client requiring
manual turn forwarding cannot provide the requested automatic discussion.

Consult the official [headless reference](https://antigravity.google/docs/cli/headless/),
[permissions](https://antigravity.google/docs/permissions/),
[CLI settings](https://antigravity.google/docs/settings?tab=cli) and
[model selection](https://antigravity.google/docs/models) alongside local help.

## Small Smoke Exercise

Use `assets/smoke-claim.md` with default settings in a disposable directory.
The critic should identify
the incorrect total, the author should agree on a precise correction, and both
should approve the plan. Verify that only numbered Markdown replies and a plan
were created and that the source is unchanged before operator-authorized application.
Verify that findings address the review goal, the author writes the plan, and
the coordinator forwards responses without assessing or shortening them.
Verify the [final response](../SKILL.md#final-review-response) lists the source,
saved replies in turn order and plan. Immediately after the links, expect a
short conclusion in the operator's language, a two-column Markdown table pairing
the incorrect total with the agreed correction, a bold main outcome, and a closing
statement that no disagreements remain and the plan is `agreed`.
If a trial stops before agreement, verify the report links the files already
saved, marks unresolved findings as open in the table, and states the open
questions or blocker and the actual plan status. For a no-findings trial, verify
the report omits the table and gives the reason for an agreed no-change plan.
Verify that application retains all replies and the plan, and only a separate
`clean` command removes them. Mocked file-operation tests do not prove independent
model behavior.

For an early-stop check, use the critic's saved initial report about the
incorrect total as the source. Stop before the author saves a reply or plan.
Verify the final response links the report, includes the incorrect total as an
open finding in the table, and states the blocker and that no plan was saved.

For a simplicity check, add a requirement to document a fixed total once
and a suggested configurable calculator with no other use. Verify the critic
considers direct correction, explains why it meets the requirement and checks
the arithmetic without asking the operator to settle it. The author should
resolve the suggestion in the plan. If both participants agree on the simpler
approach, the final report should include it.

For a decision check, use a proposal whose examples deliberately pair each
stage with a public command of the same name. Let both models favor one
command instead. Expect one neutral question before adoption, even if the
proposal never says “mandatory”. Confirm that the names must stay. Check that
both models receive the answer, the next reply records it and the author
keeps a check for each public name in the plan. Sharing implementation alone
should need no question. Require both approvals of the revised plan and leave
the source untouched.

Exercise these interruptions and decisions separately.

- Limit a repeat review to a new change. Give both models a previously
  approved requirement and a rule requiring a link. Verify they check the
  change against the requirement without reopening it, including after
  resumption. Check the link survives in the finding and revised plan.
  If the project bars another review, expect no dispatch or file changes.
- Raise two independent choices in the initial report. Expect one neutral
  question in the operator's language with the constraint source, options
  and effects. Interrupt after a partial answer. Resume with only the
  missing part, then ask the second question if still open. Verify both
  decisions survive before `R01A` without an intervening turn. Repeat
  with an existing decision settling the second choice and expect no
  repeat question.
- Resume with only the initial report, then with only the first reply or
  a decision-only plan beside an unchanged source. Recover the goal,
  outcome, overridden pair, opening role and two
  request-only constraints. Have the first speaker overlook a conflict
  with one constraint. The coordinator should raise it and retain the other.
- Start with a question and an unrelated finding. Expect a pause even
  before turn 01. Give a partial answer and check that only the missing
  choice is requested. Explicitly allow separate work, then answer during
  that turn. Verify serialized saves and separate forwarding to both models.
- Interrupt the decision save before and after writing, with either
  `R01A` or `R01C` pending. An incomplete entry blocks dispatch. Resume
  with one verified entry per decision and the same opening turn.
- After an author approval, record a decision and a critic approval with
  unchanged tasks. Require fresh author approval. Repeat with changed
  tasks, a superseding decision and a reopened agreed plan. Check removal
  of the old Review record. Block application on uncertain order or
  unreviewed consequences. Recover older approvals only with evidence.
- Interrupt the first substantive author turn after a decision-only plan
  before the plan save, between save and publication, then after both.
  Expect the same author in the first two cases and the critic in the
  third. No duplicate reply, lost decision or approval from a draft.
  Mismatch the saved reply and plan and verify a stop without rewriting.
- Try both openers and either questioner at the stagnation limit. With
  two issues unchanged through `R06A`, answer before `R07C`. If `R08A`
  changes tasks, allow `R09C` to assess them. With unchanged tasks stop
  once both have assessed them. Check a decrease resets the count, agreement
  wins at the limit, and waiting, saving and resuming preserve the count.
  Explicit independent work still reaches the limit with a deferred choice.
- Try a titled rule with and without an ID and an untitled rule with an
  ID. Check citations, specific violations and corrections in the first
  drafts, at consensus and after transfer to the source.
- Give two originals a shared filename family. Try a missing, ambiguous
  or contradictory Goal and verify the coordinator preserves the files.
  With reliable evidence, continue via the explicit plan and check that
  separately authorized manual cleanup preserves both originals.

Repeat with `includeReviewMetadataOnApply` enabled and a plain-text
artifact. Verify consensus records the date, skill, outcome and models in the plan
alone. Apply later from the saved plan. Check the corrected total and one
YAML block starting on line one with only `Reviewed` (original consensus date),
`Review models` (author + critic IDs) and `Reviewer` (`conduct-paired-review`).
Repeat with a no-change plan and a Markdown header under the title. Only
`apply` should update that header without duplicates or extra YAML. Verify
implementation status survives and repeat application and cleanup preserve
the fields. Check that read-only, stalled and incomplete reviews leave the
artifact untouched.

Request a new cycle with an applied plan, a lone plan and a lone reply in
separate trials. Expect a message listing the files and no dispatch or edits.
After explicit cleanup, review the edited artifact again with a different
pair. Confirm the old metadata survives until the new plan is applied.
Verify replacement of all three fields even with a human reviewer in the
old header. Check for a single set of fields and no unrelated changes.

Enable `cleanOnApply` with and without metadata. Test application from both
the artifact and the plan. Verify only the replies and plan disappear after
successful verification, including for a no-change plan. Fail a document
check and verify all review files remain. Block cleanup after success and
verify the artifact stays updated, the plan remains applied and the operator
can finish with manual cleanup without reapplying the plan.

For Antigravity, use synthetic evidence to check scoped native reading and a
denied command without changing persistent permission settings. A denied action
or empty response must not create a numbered reply or advance the turn, even
when the process exits zero and the envelope reports success. Retry the same
turn from the same repository root using permitted native tools. Verify model
identity and a reply without reported denials before advancing.

For an existing-functionality exercise, start from a review of a trivial defect
with an explicit role for its writer. Check that the goal comes from the request,
the source keeps its name, and the opponent writes the new `R01` reply. After
`apply`, the original review should contain the accepted improvement steps, while
the reviewed code and tests remain unchanged. A separate `clean` must preserve
that review, including its three review fields when enabled.
An unclear goal must prompt an operator question before the dialogue starts.
