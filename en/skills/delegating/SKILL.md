---
name: delegating
description: Use when choosing an executor for an independent sub-task, dispatching or reusing a worker, supervising one that is running, or verifying what handed-off work returns. Running existing commands yourself under an agreed plan, and work you do yourself from start to finish, follow executing-plans.
---

# Delegating

Place suitable outsourced work with the right executor, agreeing on verifiable deliverables and intervention conditions. Track progress from evidence after dispatch and take responsibility for adopted results.

Whether to delegate follows §4 of the standing principles; dispatch mutually independent sub-tasks in parallel within one response.

## Choose the executor

- First state what the task needs—determinism, batch scale, reviewable reasons, or gathering material and acting as it goes—then decide against what §4 of the standing principles says follows from each of the four kinds of executor.
- When checking the failure signs specific to the executor used, or comparing the cost of two paths, read the matching section of [references/executors.md](references/executors.md).
- Once you have decided on an agent (harness), prefer the current host’s native sub-agent when it meets the required model, effort, workspace, permissions, and isolation, which saves a layer of cross-host parameter passing. Use an external harness only when those requirements cannot be met, the user named another combination, or the work must run in parallel outside the host.
- Honor the model or configuration the user named for every model call: when it cannot be met, report the gap and switch only with the user’s consent; set aside results that the response confirms ran under a different configuration.
- For calls that cost money, trial runs included, stay within the authorization the user gave; ask before going beyond it.
- The “Reuse or restart” and “Brief shape” sections below apply only to workers that hold a session.

## Reuse or restart

- Before dispatching, inventory existing workers, their problem domains, and local context. Reuse a worker when the domain and assumptions still hold; restart when the task changes domain, premises changed, old context would mislead, or an independent review is needed.

## Brief shape

- A new worker that does not inherit your context needs a self-contained first prompt with the necessary context and no dangling pronouns. A reused worker, or one that inherits your context, needs only the increment. For a review that must be independent, use a worker that does not inherit your context, and give it the material, not your conclusion.
- Give an executor a concrete outcome and narrow freedom; give a reviewer or judgment-heavy worker the goal, evidence, and boundary without prescribing a mechanical path.
- State that its user is the main agent, and tell it to ask rather than guess when only you can answer.
- When creating a worker, set the model and effort explicitly when the host supports it rather than relying on defaults; when the host requires inheritance, check the inherited configuration against the requirements. On return, verify the configuration that actually ran and mark anything you cannot verify as unverified. When reusing a worker, keep its configuration unless it conflicts with the new task.
- If the user supplied a sub-agent prompt, execute it verbatim.

## Delegation is not hand-off

Before dispatching, specify the deliverables, verification evidence, and intervention conditions. Judge progress and quality by actual artifacts and checkable evidence; a running status proves only that the executor is alive.

Waiting after dispatch follows §3 of the standing principles. Intervene upon a completion or error notification, past an agreed deadline, when coordination is needed, or when evidence shows execution drifting from the goal. When reliable observation is unavailable, schedule needed checks according to risk.

Take over based on whether the executor can keep delivering results that meet the requirements.

## Verify returns

Treat every returned claim as unverified. Check numbers and facts against primary artifacts, challenge the reasons given, and resolve conflicts between results before adopting them.

Before delegating fixes for review comments, decide what to accept or reject under §8 of the standing principles. Hand the executor the problems, boundaries, and acceptance criteria the main agent decided to address. Re-submit for review only when an established process requires it or when specific issues still needing independent judgment can be named, and state that basis when dispatching.

## Completion criterion

The choice of executor points to the task need it serves; every dispatch or reuse points to a problem domain and context rationale; every adopted conclusion points to primary evidence or an artifact personally checked by the main agent.
