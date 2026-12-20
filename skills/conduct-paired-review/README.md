# Conduct Paired Review

Review a source file or specified project functionality with two models acting
as author and critic. They exchange Markdown replies and agree on improvements.
The reviewed artifact can be a design, a description, a project file or
an initial review. The coordinator starts both models in the source repository's
root. Each model investigates independently using native reading and search tools.

There are two goals: **refine the original intent** and **improve existing
functionality**. The skill derives the goal from your initial request and context.
If the intended goal or result is unclear, it asks you before starting.

When a review starts or resumes, both models receive the project's rules,
review boundaries, approved requirements and prior decisions. If the project
limits a repeat review to new changes, the models check those changes
against earlier decisions without reopening them.

```text
$conduct-paired-review "<absolute-path>/artifact.md"
```

For `artifact.md`, the discussion creates only:

```text
artifact-R01C.md
artifact-R02A.md
artifact-R03C.md
artifact-RP.md
```

Names preserve the original spelling: `AUDIT.md` produces `AUDIT-R01C.md` and
`AUDIT-RP.md`.

The critic starts a fresh review. Each model then answers its opponent. The
plan lists concrete changes, unresolved questions and acceptance checks.
Both models must approve it. After the first plan assessment, four substantive
replies without reducing open issues normally stop the review as `stalled`.
This limit is configurable. Both models get to assess the result of your
decision before a stall. Progress has no fixed round limit.

The author maintains the plan. On every pass the critic checks correctness,
edge cases and unnecessary complexity in the reviewed work, the plan and
its own recommendations. Both models favor the simplest solution that meets
the goal and preserves required guarantees. The author incorporates supported
simplifications or explains why the extra complexity is needed.
The coordinator passes their turns and materials without
reviewing or editing their responses. Messages stay focused on the substance,
without filler or unnecessary repetition. Participants choose the detail needed
to resolve the question; there are no length targets or mandatory repetitions.

Both models can investigate the system to understand the source and verify facts.
They record significant findings, evidence and implications in their replies,
expanding the context available to subsequent turns and resumed discussions.
When an answer cannot be established, they say so and identify hypotheses or
questions deferred until clarification.

When either model finds a project rule violation, it explains how the
work violates the rule and proposes a correction. From the first draft,
each finding and related plan task includes the full rule title preceded
by any assigned ID. For untitled rules, the models keep the ID if present
and summarize the requirement. Findings and plan tasks retain any links
the project requires.

The source keeps its original name and remains separate from the numbered replies.
The replies and plan are the complete discussion record. Reuse the source or plan
path to continue.

The final chat response lists links to the original document, every saved reply
in turn order, and the review plan if it exists, using their actual filenames.
Immediately after the links, you get a brief report in your language. It opens
with a short conclusion, pairs the critic's findings with their resolutions in a
**Problem / What we agreed on** table, highlights the main outcome and key
decisions, and closes with any remaining disagreements and the plan status. The
report uses the saved replies and plan. When a saved critic report is the source,
the summary also uses its findings, even if the review stopped before any replies
or plan were saved. Open findings are marked in the table, which is omitted when
there are no recorded findings. If agreement was blocked, the report explains
what prevented it.

## Decisions During Review

The models check the available evidence and handle technical disagreements,
wording and implementation details themselves. The coordinator asks you when
an unresolved choice would materially affect the result or when a proposed
change would undo a deliberate design choice, even if both models prefer it.

For example, a proposal gives each stage a public command with the same name
as the stage. The models can simplify the shared implementation on their own.
Before removing those commands, the coordinator might ask, “Should each stage
remain directly callable by name, or may we replace those commands with one
entry point and require callers to specify the stage as an argument?”

The coordinator asks one question at a time in your language, explaining
the options, their effects and where any known constraint comes from.
The review pauses until you answer. The models can continue on independent
issues only if you explicitly ask them to. The author immediately saves
each decision in the plan, creating it if needed. If you answer in part,
the coordinator clarifies the missing part before moving to the next
unresolved question. Waiting and saving leave the turn order and
stagnation count unchanged.

The coordinator verifies the save and passes your answer to both models.
An interrupted review can resume without repeating a settled question.
Both models must approve the plan after your decision, even if the tasks
stay the same. Only an explicit `apply` authorizes the document update.

## Skill Configuration

Run these commands in the repository where you use the skill:

```text
$conduct-paired-review init
$conduct-paired-review update
```

Settings live in the repository-root `conduct-paired-review.json`, outside the
installed skill. `init` creates it from the bundled [template](config.json) if
it is missing. `update` validates the existing file and preserves your values.
Commit it and edit it directly or ask an agent to change it. When no changes are
needed, the skill replies `nothing to do`.

Defaults select Codex as author and Claude as critic. Antigravity is also supported,
using its own client and Gemini model selection. Override either role in the prompt
or change the defaults in the settings. Ongoing discussions keep the participants
recorded in their plan. See [configuration details](references/protocol.md#configuration).

For Antigravity headless runs, the coordinator checks native read access and
shell execution permission separately. Empty or permission-blocked responses
leave the turn pending.
See [runtime guidance](references/runtime-execution.md#antigravity).

## Review Status

At consensus the author records the date, reviewing skill, actual models by
role and outcome in the plan. The reviewed artifact remains unchanged.

Set `"includeReviewMetadataOnApply": true` in project settings to copy
three fields from the plan only when you run `apply`, including for a plan
without revisions.
The default is `false`. Existing settings without this key work unchanged.

- `Reviewed` is the date of consensus, even if you apply the plan later.
- `Review models` lists the actual author and critic model IDs joined by ` + `.
- `Reviewer` is `conduct-paired-review`.

This works for documents such as designs, descriptions and initial reviews.
Existing metadata keeps its format. Plain text gets
[Obsidian YAML frontmatter](references/protocol.md#artifact-metadata).
The result stays in the plan. Implementation status stays unchanged.
Read-only reviews and code receive no metadata. Repeating `apply` or running
`clean` leaves the fields intact.

## Apply Or Clean

```text
$conduct-paired-review "<absolute-path>/artifact.md" apply
$conduct-paired-review "<absolute-path>/artifact-RP.md" apply
$conduct-paired-review "<absolute-path>/artifact.md" clean
```

Pass either the artifact or its plan. For `artifact.md`, the skill finds
`artifact-RP.md` beside it and checks that the plan exists before applying it.
A bare filename such as `artifact.md` is resolved from the current working
directory. If the plan is missing, the skill reports this and stops.

`apply` accepts the agreed plan and asks the author to update only the original
document. For a functionality
discussion, it transfers the agreed steps into the initial review as an accepted
improvement plan. The operator implements those steps in their own workflow.
The plan uses `agreed` once both participants confirm it and `applied` after
the author verifies the document update.

By default the replies and plan stay until you run `clean`. To remove them
automatically after a successful `apply`, set `"cleanOnApply": true` in
`conduct-paired-review.json`. This also deletes the review record in the plan.
The original artifact, accepted steps and any metadata survive. The two
settings work independently.

Cleanup starts only after the document and saved plan have been verified,
including for a no-change plan. A failed or repeated application never
triggers cleanup. If cleanup fails, the update stands. Use `clean` to remove
remaining files or abandon a discussion. With no files to remove, manual
cleanup replies `nothing to do`.

If filenames could belong to different originals, the coordinator checks
the selected plan's Goal and discussion before resuming or removing it.
Unclear ownership stops cleanup. If automatic cleanup stops after a
successful update, the update stands and manual cleanup needs your command.

## Review The Same Artifact Again

If you request a new cycle while any previous reply or plan remains, the
skill lists those files and stops. It never clears them automatically.
Use a separate `clean` to remove them when ready, then start a new review
of the current artifact. Its existing metadata does not block a new review.

The old fields stay untouched through discussion and consensus. With
`includeReviewMetadataOnApply` enabled, applying the new plan replaces all
three fields in place, even if the reviewer changed. The artifact keeps only
the latest applied review. Repeating `apply` for the same plan changes nothing.

## Start With Project Functionality

Name the functionality to review and omit the starting file.

```text
$conduct-paired-review Review runbook history retention in this project
```

The critic first investigates the requested functionality and saves its report
as an original source file such as `runbook-history-review.md` at the project
root. You can specify a different report path. The author then writes
`runbook-history-review-R01A.md` and creates or updates the plan beside the
report. The critic's next reply is `runbook-history-review-R02C.md`.
See [the functionality workflow](references/functionality.md#start-with-project-functionality).

## Start From An Existing Review

Identify the source as an existing review and state your intended goal. A marker
in its filename can identify the writer's role. The opponent replies first.
Without a marker, specify the role in the prompt. For example, "This initial
review is from the author."
The skill keeps `checkout.md` unchanged and asks the critic to create
`checkout-R01C.md`. The source review is not a numbered dialogue turn.

If the prompt conflicts with the marker, the skill asks for clarification before
changing files. When the goal is to improve existing functionality, the plan
develops and agrees on the necessary improvements or reconsiderations. `apply`
then incorporates them into the initial review for the operator's future work.
It does not change the system. See [the functionality workflow](references/functionality.md).

Read [SKILL.md](SKILL.md) for the agent workflow. The optional filename and
configuration helper requires Python 3.14. The [smoke claim](assets/smoke-claim.md)
contains a deliberately incorrect total for a small review exercise. Automated
tests cover file operations and settings; they do not establish model behavior.
