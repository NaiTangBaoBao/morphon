# How Morphon is organized

**Morphon is meant to become an organization that can hold a goal over time, form its own division of work, and change how it works from the results it actually delivers.**

People set direction, the standard of acceptance, and the decisions only a person should make. Morphon judges the next step inside those conditions, has members carry the work through, keeps results that can be checked, and lets those results shape the next round.

This page is the product idea. It is not an implementation guide. The [early preview](#where-the-early-preview-stands) section says what is already real. The Chinese introduction is the repository [README](../README.md).

## What it is

A fixed workflow can coordinate several agents for one run. The workflow itself does not change. Morphon is aimed at an organization: responsibilities can form and later be revised; a finished piece of work can teach the next one; a person can leave and, on return, see progress, risk, and the decisions that still need them.

A member is a lasting identity. What it did, and under what conditions that work was accepted, stays with that identity. Duties can change. The identity does not. Work that one member can finish can stay with one member. When the work needs complementary judgment or an independent check, the organization decides who else joins.

One organization can carry different kinds of projects. Each project keeps its own goals, materials, and delivery responsibility. Members may work across projects, and general methods may be shared. Sharing stops at what the project allows. One project's materials and conclusions do not cross into another.

## Two layers

People have limited attention. They understand progress by memory, search, and asking. Members need an exact handoff of responsibility, version, and acceptance. Put both in one stream and people drown in process, while the organization slows down to sound like chat. Morphon separates them.

```mermaid
flowchart TB
  person["Person"]
  chat["Human layer: one project, one long-running conversation"]
  org["Organization layer: division of work, handoff, review, evidence, learning"]
  view["State and evolution: what it is now, and why it became that"]
  person <-->|"discussion, goals, correction"| chat
  chat -->|"confirmed goals and decisions"| org
  org -->|"progress, conclusions, decisions for a person"| chat
  org --> view
  view --> person
```

**The human layer** follows how colleagues actually talk. A project is usually one long conversation. People state goals, offer ideas, ask for reasons, and correct direction. Members report progress and results, explain a judgment, offer options, and respond to what people say. What is worth saying to a colleague stays here. Step-by-step operations, routine handoffs, and line-by-line review traffic stay in the next layer. When someone needs to check, they open the record and the result from the conclusion.

A task is a unit of work inside the conversation. It is not a new conversation. A new thread for every small task breaks the history and hides the organization.

**The organization layer** is where members actually move the work. Who is responsible, what the next step is, what is still missing, and which version was accepted all stay here. Members hand off by precise reference. They choose the form of collaboration the problem needs: look at a colleague's version and its checks, take over asynchronously, or bring a real disagreement back to the conversation.

People do not need to watch this layer operate. They should be able to see its **state and evolution**: which members exist, what they are responsible for, how they have done lately; each project's goals, progress, and accumulated knowledge; the organization's current shape and the methods in use; and how each of these became what it is, with the reasons. Evolution records the change and why it happened. It is not an operations log.

## Design

These five behaviors belong mainly to the organization layer. On the human side they should show up as less chasing, a context that can be picked up again, and enough material when a decision is actually required.

| | What the organization should do |
| --- | --- |
| **Keep moving** | Compare the goal with results already in hand. Find the gap, arrange the work, check the result, and choose the next step. Continue when the conditions are met, without waiting for another "please continue". After an interruption, resume from confirmed progress and first sort out actions whose results are still unknown. When nothing can move, record what it is waiting for. |
| **Self-organize** | Divide work from the task, who is available, and past performance that can be checked. Decide how many members are needed. Leave one-person work with one member. When complementary skill or an independent judgment is needed, see whether current members can cover it before adding anyone. |
| **Self-revise** | As tasks and conditions change, change the number of members, their duties, and how they collaborate. A need that keeps returning can become a stable duty. A need that disappears can be merged or retired. Work in progress moves with the responsibility. |
| **Self-evolve** | A change in the organization is tested against later real outcomes. A reversible method can be tried on a small slice of work, compared on quality, rework, time, and cost, and then kept, revised, spread, or withdrawn. One improvement is only a hypothesis. |
| **Self-learn** | Success, failure, and review become experience the next piece of work can use. Experience carries its source, the conditions where it applies, how much confidence it deserves, and known counterexamples. Later work can find it, try it, record whether it helped, and revise or retire it when a counterexample appears. Members can develop a specialty. When people change, methods that have already been checked can remain. |

Judgment comes from the work itself. A delivery should show who was responsible, what acceptance looked at, and whether the result held. Unverified results, conflicting evidence, and items still to be checked stay explicitly unknown or disputed.

Some rules are not open to negotiation: the edges of resources and permission, the rule that two members do not overwrite the same result at once, the requirement that a delivery carry a checkable result, and the requirement that a person approve anything irreversible or outward-facing. Division of work, handoff, how review happens, and whether to add a member are the organization's own arrangements. A bad arrangement wastes effort. It can be withdrawn.

## How work moves

A confirmed piece of work answers three questions: who is responsible now, what the next step is, and what must be true before it continues.

```mermaid
flowchart TD
  goal["Goal and acceptance"] --> gap["Compare with the present and find the gap"]
  gap --> task["Form the work, the owner, and the dependencies"]
  task --> do["Do the work and leave a checkable result"]
  do --> check{"Another member accepts it"}
  check -->|"accepted"| ask["Ask a person before it takes effect outward"]
  check -->|"changes needed"| task
  check -->|"still missing something"| wait["Record the wait; other ready work continues"]
  ask --> learn["Record whether this way of working helped"]
  wait --> gap
  learn --> gap
```

1. **Find the work.** Compare the goal with the current facts and name what still blocks it. New evidence reorders the queue. When nothing can move, record the wait. When that arrives, judge again.
2. **Organize the collaboration.** A hard problem opens up first. Members offer hypotheses, doubts, and counterexamples, and add evidence when the disagreement matters. The close keeps both the choice and the questions still open. The decision then becomes work with an owner, dependencies, and acceptance conditions.
3. **Do the work and accept it.** The member who does the work leaves a result that can be checked. When an independent check is required, another member judges pass, return for changes, or blocked. Only actions and results that match count as progress.
4. **Wait, resume, and close.** While waiting on a dependency, an approval, or a resource, record what is waited on, who follows it, and what resumes the work. Other work that is ready continues. After an interruption, unknown results are checked first, then the work continues from what is already confirmed. When the goal is met, the delivery and the acceptance stay.

Ideas in discussion remain context. A confirmed goal or decision becomes a commitment with a source, acceptance conditions, and authorization. A correction can lead to a clarification or a proposed adjustment. Changes to the goal, scope, permission, or the boundary of investment follow authorization.

## Self-organization

Structure grows out of collaboration. The start is a few members and a few projects. After real work together, recurring partners appear, then duties that keep owning one kind of work, then groups that stay around one direction, and later perhaps larger forms across projects.

That is one path suggested by human organizations. Another path is open: pools of skill any project can call; groups that form around a goal and dissolve when it is done; work assigned from delivery record and reputation; or duties that shift with the phase and have no fixed edge. Whichever form appears, it has to answer who is responsible, who is collaborating, and how that collaboration is going. Forming, merging, and dissolving are tested by later delivery, and can be withdrawn.

```mermaid
flowchart LR
  start["Members and projects"] --> work["Finish concrete work together"]
  work --> form["Partners, duties, groups, or another form"]
  form --> test{"Did later delivery get better"}
  test -->|"yes"| keep["Keep it, and reuse it where allowed"]
  test -->|"no, or no longer needed"| undo["Revise, merge, or dissolve"]
  keep --> work
  undo --> work
```

Scarcity is also a reason for new duties to appear. Only so much work can move at once. Outside capacity has a rate. A person's attention for approvals is finite. Once that pressure is visible, the organization has something to decide from: continue, change the method, lower the parallelism, or ask a person to look. The product does not hard-wire a budget department or any similar structure. Who may adjust investment follows the method currently in effect. That method can be tried and withdrawn.

What members gain from the work is of two kinds.

- **Knowledge** is a fact about the subject. How a project's materials are arranged. A known flaw in a data set.
- **Experience** is a judgment about method. Which check to run first. Why a certain handoff reduced rework. Experience always carries the conditions where it applies, the evidence, and known counterexamples.

Both come from the work itself: doing it, failing, review, argument, and correction. They accumulate at three levels. A member's history stays on that identity. People on the same project build a shared asset later members can find, cite, and revise, so the project does not lose what it learned when members change. A method verified across projects can become an organizational asset inside the allowed scope, and its effect in the new setting is recorded. An entry that was written down and never used again is not yet an asset.

## Self-revision and self-learning

The organization changes itself from performance that can be checked: the duty that was actually carried, the acceptance result, the time, the rework, changes that crossed a boundary, and cost that can be verified. When cost or responsibility cannot be matched, it stays unknown. One success can suggest a hypothesis. Lasting change needs several deliveries that can be compared.

```mermaid
flowchart LR
  see["See the bottleneck in rework, waiting, or misunderstanding"] --> propose["Propose a change that can be withdrawn"]
  propose --> trial["Try it on a small class of work"]
  trial --> compare["Compare quality, rework, time, and cost"]
  compare --> decide["Keep, revise, or withdraw"]
  decide --> memory["Write experience with conditions and counterexamples"]
  memory --> see
```

1. **See the problem.** Locate the gap in follow-up questions, misunderstandings, rework, or failed checks, and propose a change that can be tested.
2. **Try it.** Try within the current permission and the investment this work allows. A trial can start with one kind of handoff, or combine several methods. How people and members work together can change too: feedback gathered at acceptance, and an immediate conversation only when a judgment is required.
3. **Compare.** Measure acceptance quality, rework, follow-up questions, time, and cost on similar work. Less conversation is only an observation. Quality of acceptance and whether the work actually moves decide whether the method worked. When people were interrupted, and whether the material was enough to judge, count as well.
4. **Reuse or withdraw.** A method that keeps working becomes team experience that can still be withdrawn. A failed trial keeps its reason, so the organization does not repeat it. A general method may be shared across projects, with its conditions, evidence, and counterexamples. A project's own materials and permissions stay under the existing authorization.

A method that survives checking becomes experience. Later work records whether it was used and whether it helped. The performance of a member, a team, and a project stay separate, so an improvement can be attributed to who did the work, how they collaborated, or a change in tools.

## What people decide, and what the organization decides

People set a few conditions that are enough to judge: the goal and the acceptance standard, the resources and permissions that may be used, and the matters a person must decide. Some duties and methods may be given at the start. The organization may adjust them inside the authorization.

Decisions reserved for a person: changing the goal or the acceptance standard, widening permission or the boundary of investment, irreversible action, and merging a result into the version in use, publishing it, or any other outward effect.

The organization handles the rest of daily progress: finding work, assigning responsibility, choosing how to collaborate, recovering from failures that can be recovered, and trying a new method where that is allowed. Organizational changes — adopting a method, adding or ending a duty, adding or retiring a member, forming or dissolving a group — are the organization's to make. The conversation gets a short note a person can read. State and evolution can be inspected. The change can be withdrawn.

When a reserved decision is reached, the organization brings the facts, the options, and the consequences, and keeps moving any independent work that is still ready. A person can inspect, correct, pause, or withdraw authorization at any time.

## What a person sees

Opening Morphon shows a workspace, not the internal stream of operations.

- **Conversation.** Human direction and member replies stay together, with current goals, recent member activity, and items waiting for approval.
- **Work.** How a goal becomes visible tasks and member activity.
- **Changes.** Code changes and review stay with the same piece of work, so the decision and the result meet.
- **Decisions.** Matters a person must settle stand apart, with enough material to judge.
- **Organization.** Members, methods in use, and a timeline of change. Notes about organizational change in the conversation appear here as well.
- **Evolution.** By design, a person should be able to say what changed for a member, a project, or the organization, why it changed, and what the effect was. The early preview already shows members, methods, and a timeline of change. Picking up a long-lived goal from one page after time away is still ahead.

The interface does not prescribe how members form teams or hand off work, and it does not turn one internal shape into fixed navigation. What the product holds stable for people is the boundary: goals, acceptance, investment, permission, and the decisions only a person should make.

## Responsibilities it is being built to hold

The two pictures below are the kind of responsibility Morphon is being built to carry. They show where the design is going. They are not projects the early preview already runs day to day.

**Keep improving the product itself.** People set the investment and the release boundary. The organization finds problems in real use, chooses what to do next, arranges the work and the acceptance, and follows what happens after a release is allowed. It might notice that work starts quickly while acceptance keeps stalling, because reviewers have to hunt again for the original material. It can change the handoff first, see whether waiting and rework fall, and only then decide whether to move or add members, recording why each change was made and how later delivery went. A change of product direction, or a release, comes back to a person with results that can be checked and with the choice in front of them.

**Carry work that stays open for a long time, often with incomplete evidence.** People set the boundaries of investment, data, and outside collaboration. The organization turns the materials, methods, and checks already in hand into a path that can still move. When data is missing, it delivers what the current material can support and names the observation that is still needed. When two explanations both fit what is already known and point to different conclusions, effort shifts from fitting more closely to finding which new observation would tell them apart. When new evidence arrives, the work continues along the original goal and the conclusions already recorded. An earlier explanation can be withdrawn, and the reason goes into the next round.

The two can feed each other. A break that keeps appearing in the research can become an improvement to the product. After that improvement is checked, it goes back into the next round of research to see whether it actually helped. Each side keeps its own materials and conclusions. What they share is collaboration experience that has been authorized and can be reused.

## Where the early preview stands

The current release is **0.1.0 Alpha 1**. It is for evaluation. It is not yet a stable product one can leave running unattended. The workspace and its configuration can still change.

**Already in place**

- A project keeps one long conversation. Tasks are work inside that conversation.
- One goal can become a delivery that another member has reviewed. The member who does the work and the member who reviews it are not the same. When changes are needed, the work returns to the person doing it, without someone chasing each item. A person approves before the result takes effect outward.
- Conversation, work in progress, code changes, and items waiting for approval share one workspace, in light and dark.
- Members, methods in use, and a timeline of organizational change can be inspected.
- Unfinished work can be handed on, together with a method already used and the reason for it. The organization can propose a method, try it in a bounded scope, and then keep or withdraw it.
- When use runs past the earlier estimate, that pressure is visible. Work does not stop because a number was reached. In one trial, a member asked to adjust investment from the amounts actually used on earlier tasks. That trial did not yet produce a new duty or a new rule.

**Still ahead**

- After people leave, the organization keeps finding the next batch of work against a long-lived goal, until the goal is met or the wait is written down.
- Round after round of similar delivery — quality, rework, time, and cost — decides whether a method stays, changes, or is withdrawn, and that loop is ordinary.
- Experience that has been checked is found on the next similar piece of work, and revised or retired when a counterexample appears.
- Partners, duties, groups, or other forms grow out of sustained real work, and a person can see why from state and evolution alone.
- Work keeps running steadily after the workspace is closed.

These capabilities have a place in the product. Sustained real work has not yet made them ordinary.

## See also

- [Install](install.md)
- [Visual demo](../demo/README.md)
- [Releases](https://github.com/NaiTangBaoBao/morphon/releases)
