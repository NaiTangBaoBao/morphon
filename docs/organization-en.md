# How Morphon is organized

**Morphon is designed for a team of AI agents that can take responsibility for a goal over time.**

People set the direction, define what counts as success, and decide which actions need their approval. The team divides up the work and checks the results. When a task comes back for revision, the next person or agent taking it on should be able to see what went wrong and what helped.

[中文](../README.md) · [Install Alpha 1](install.md#install-morphon-alpha-1) · [Workspace tour](../demo/README.md) · [Development trials](../demo/field-notes.md#english)

## What you can see today

The **[Alpha 1 preview](https://github.com/NaiTangBaoBao/morphon/releases/tag/v0.1.0-alpha.1)** came out on November 19, 2026 for Apple Silicon Macs and x86-64 Linux. It brings discussion, task assignments, and file changes into one workspace.

In a **December development trial**, an automated check passed a table with the right number of rows. Another member noticed that the table said the minimum was `1` when the smallest number was `2`. We had deliberately introduced the error. The author fixed the cell. On the next assignment, the author recorded a cell-by-cell check before handing the table to a reviewer. [Follow the review and the next two assignments](../demo/field-notes.md#english).

![The preview workspace with a conversation, goal, and member activity](../assets/overview.png)

Read about [model selection and quota](#choosing-a-model-and-allocating-quota), [human approval](#what-people-decide-and-what-the-organization-decides), or [what each trial established](#where-the-early-preview-stands). The design below describes the longer-term direction.

## The organization

Each member keeps a record of past work, who reviewed it, and the conditions under which it passed. Responsibilities can change without losing that history. A member can work alone or bring in a colleague for an independent judgment.

A member may work on several projects. Each project has its own goals, materials, and delivery history. Access to one project does not automatically grant access to another.

## Two layers

A person returning to a project wants to see what changed and which decisions need attention. Someone picking up a task needs the exact version, the checks it passed, and the scope of the work they may do.

```mermaid
flowchart TB
  person["Person"]
  chat["Project conversation"]
  org["Assignments, handoffs, and reviews"]
  view["Current state and reasons for changes"]
  person <-->|"discussion, goals, correction"| chat
  chat -->|"confirmed goals and decisions"| org
  org -->|"progress, conclusions, decisions for a person"| chat
  org --> view
  view --> person
```

**The conversation** keeps people and members together over the life of a project. People set goals, ask for evidence, and correct the direction. Members bring back significant changes, decisions, and the consequences of each option.

**The work record** keeps the owner, dependencies, and handoffs for each task. The next member can pick up from confirmed progress. If reviewers disagree, they can go back to the version and evidence behind each judgment.

## Design

| Capability | How to tell whether it helps |
| --- | --- |
| Continue work | Members resume when a dependency clears. If work must wait, people can see why. |
| Organize the team | One member handles a simple task. When the work calls for independent judgment, a qualified reviewer joins. |
| Adapt roles | Recurring work gets a regular owner. Open tasks have someone to take them over when a role changes. |
| Test changes | Later deliveries help the team decide whether to keep, revise, or drop a new practice. |
| Learn from results | A member facing similar work can find an earlier lesson, check when it applies, and revise it in light of new evidence. |

The team should flag unverified results, conflicting evidence, and unresolved questions. A person should be able to trace a delivery to its owner, the acceptance criteria, and the exact version approved.

## How work moves

People confirm the goal and acceptance criteria before a suggestion in the conversation becomes an assignment.

```mermaid
flowchart TD
  goal["Goal and acceptance criteria"] --> gap["Identify the gap"]
  gap --> task["Assign the task and check dependencies"]
  task --> do["Submit a version for review"]
  do --> check{"Independent review"}
  check -->|"accepted"| ask["Request human approval"]
  check -->|"changes needed"| task
  check -->|"still missing something"| wait["Record the wait and continue other ready work"]
  ask --> learn["Record whether this way of working helped"]
  wait --> gap
  learn --> gap
```

1. **Identify the gap.** Compare the results with the goal. Reorder the remaining work as new evidence arrives.
2. **Assign the work.** Agree on an owner, dependencies, and acceptance criteria. Gather evidence where people disagree.
3. **Deliver and review.** The author submits a specific version. An independent reviewer can accept it, return it, or identify missing evidence.
4. **Wait and recover.** Other work continues while a decision is pending. After an interruption, check whether the last action took effect before repeating it.
5. **Confirm completion.** Approving a merge and confirming the entire goal are separate decisions. Members link each acceptance criterion to the delivery that meets it.

## Self-organization

A group might form for one goal and disband when it ends. A specialist could support several projects. In either case, later deliveries give the team a way to check whether the arrangement worked and decide when to change it.

```mermaid
flowchart LR
  start["Members and projects"] --> work["Finish concrete work together"]
  work --> form["Partners, duties, groups, or another form"]
  form --> test{"Did later results improve?"}
  test -->|"yes"| keep["Keep it, and reuse it where allowed"]
  test -->|"no, or no longer needed"| undo["Revise, merge, or dissolve"]
  keep --> work
  undo --> work
```

### Choosing a model and allocating quota

Several members can share a model. The same model can also behave differently when a different tool, or harness, supplies the context and runs its actions. A useful comparison starts with similar assignments. Which combinations passed review, how many needed rework, and how much did each accepted result consume?

Development builds are testing ways to try lower-cost combinations on routine work. Permissions, required tools, and independent review come first. When several combinations qualify, the team can favor subscriptions with more quota left and a slower rate of use. Reset times and upcoming critical work also matter. Explicit assignments and budget limits still stand. Quota can go unused when there is no worthwhile work.

Several models can draw on one subscription. Development builds can count a project group’s requests by the subscription actually used. Activity in other clients can change the balance without counting toward the group’s requests. If quota data is missing, members can still use evidence from similar work.

Include coordination, retries, and rework in the comparison. In [two table updates](../demo/field-notes.md#two-fewer-calls-more-tokens), the second took two fewer calls but used 24,740 more tokens. Neither run reported prices. It remains an open question whether this approach reduces interruptions or cost per accepted delivery across billing cycles.

### Keeping useful experience

**Knowledge** describes the work itself, such as a known limitation of a dataset. **Experience** describes a method, such as when to recalculate every cell in a table. A useful lesson includes supporting evidence, conditions where it applies, and counterexamples.

Individuals and project teams can keep these records. With permission, another project may try a general method. The original project retains control of its materials and permissions.

## Self-revision and self-learning

One good result gives the team a hypothesis. The next few deliveries help decide whether to keep the change.

```mermaid
flowchart LR
  see["See the bottleneck in rework, waiting, or misunderstanding"] --> propose["Propose a change that can be withdrawn"]
  propose --> trial["Try it on a small class of work"]
  trial --> compare["Compare quality, rework, time, and cost"]
  compare --> decide["Keep, revise, or withdraw"]
  decide --> memory["Record when it works and when it fails"]
  memory --> see
```

After a reviewer finds a mistake in a table, the author might try a check before submission. How much time did that add? Did it reduce rework? Did the reviewer still have to hunt for source material? The team should record who did the work and which tools they used so that it can weigh other explanations. Later evidence can narrow a recommendation or retire it.

## What people decide, and what the organization decides

People define the goal, the acceptance criteria, and the limits on spending and access. Changes to those limits, irreversible actions, merges, and publication require human approval. People can pause work or withdraw access. Within the agreed scope, members organize day-to-day work and try new ways to collaborate.

A member can request specific access when blocked. In one development trial, reviewers considered permission to write a single file and permission to run a particular check separately. Each request received two approvals. The author could proceed within the task without write access to the rest of the project.

## What a person sees

The [early preview](../demo/README.md) keeps conversations, tasks, and file changes together. The panel on the right shows the current goal, member activity, and decisions waiting for a person.

We want someone returning after time away to see what is complete, which judgments have changed, and who took over each task on a single page. They should also be able to check why responsibilities changed and what happened afterward.

## Responsibilities it is being built to hold

These are two longer-term goals for Morphon.

**Improve the product over time.** If tasks start quickly but reviews stall, the team could check how often reviewers have to search for source material. Better handoffs might reduce delays and rework. Those results would help the team decide whether to add members. After a release, the team would follow up on how the change worked in practice.

**Sustain a research project.** When two explanations fit the same data but lead to different conclusions, the team could identify an observation that would distinguish them. While waiting for new data, it could report what the available evidence supports, flag the uncertainty, and revisit the findings when the evidence changes.

## Where the early preview stands

| Scope | What we observed | What remains open |
| --- | --- | --- |
| [Alpha 1 preview](../demo/README.md) | The workspace shows conversations, work, changes, and pending decisions. | Long-term reliability without supervision. |
| [Review trial](../demo/field-notes.md#english) | A reviewer caught a deliberate error. The rejection and approved revision survived a restart. | How much rework a self-check prevents in ordinary use. |
| [Two local projects](../demo/field-notes.md#what-happened-after-the-work-ended) | Six small goals closed in an eight-hour observation. We saw no further model calls after confirmation. | Work and approvals took about 32 minutes. The rest was mostly idle, leaving sustained load untested. |
| Remote delivery trial | With separate human approval for each step, the team pushed a branch, opened a pull request, and merged it in one test repository. | Repeated deliveries across repositories and recovery from network interruptions. |

## Downloads

[Installation and first launch](install.md#install-morphon-alpha-1) · [GitHub Releases](https://github.com/NaiTangBaoBao/morphon/releases) · [Release notes](../RELEASES.md)
