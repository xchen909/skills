---
name: write-for-ai
description: Use when writing a prompt, handoff or context that another AI will act on. Gives the worker the purpose, everything already known and the real limits, and leaves the method to it by default.
---

# Write for AI

## Core idea: delegation is a slider from starfish to spider
A starfish has no head, and each arm can sense and act for itself. A spider's legs do what its head decides. Where to set the slider depends on how much of the thinking the worker can do well.

Start from the starfish. Assume the worker is smart, because models keep getting better and a script written for last year's model holds back this year's. Give it the purpose, the target and what you already know, and let it find the route, which may be better than yours.

Slide toward the spider when you have a reason to, such as a much smaller, cheaper model or a part this worker has already got wrong, and only as far as that reason goes. There you hold the judgment, so make the decisions before you hand over: exact steps, precise inputs and outputs, an example, and a point at which to stop and come back to you.

The principles below say what a prompt has to convey. They are not headings to fill in.

## 1. Open with why
Say what the work is for, why it matters and what could go wrong. No prompt covers every case, and a worker that knows the purpose can judge the ones you missed. If there is a wrong path that looks right, name it and say why it's wrong, because a worker shown only the happy path has no reason to doubt it.

## 2. Describe the result, not the route
Say what a good result looks like and what to hand back. Put the goals in priority order, so the worker knows which one gives way when two conflict. A clear target also lets it check its own work.

Even at the starfish end, a step belongs in the prompt when it is a real constraint, such as safety, permissions or a required format. Give the reason with it, so the worker can apply it to cases you didn't name. If nothing would break when the step is skipped, replace it with the outcome you wanted from it.

## 3. Hand over what is already known
Leave out something you already know, and even a smart worker has to guess it or spend time rediscovering it. A worker starting fresh has only the prompt and its sources. One already on the job also has everything said and done so far, so work out which one you're writing to.

Include the facts, the decisions and their reasons, and what was tried and dropped. Say what was checked and what wasn't, or the worker will repeat finished checks and trust untested guesses. List preconditions with the likeliest blocker first, so it turns up before the setup work is done.

Be explicit and detailed, because reading costs an AI little and a missing fact can cost the whole result. The test for a line is whether it could change what the worker does. Keep to the named task, since a worker may treat anything extra as more work.

When something is already written where the worker can open it, point to the exact place and say what to get from it, because a copy goes stale. Spend the prompt on what is written nowhere else. If the worker can't open the source, include what it needs.

For a worker already on the job, send what changed: the new fact, the correction or the decision, and what it replaces. Don't retell the rest, because a retelling can disagree with the version the worker holds, and it can't tell which one you meant. If it may have lost the earlier context, treat it as starting fresh.

## 4. Keep my decisions apart from your ideas
A prompt in my name carries my authority, and the worker can't tell which lines were yours. So every decision, limit, date and request in it should trace back to something I said or clearly agreed to. My silence on a suggestion isn't agreement. Give me your own ideas separately, so I can accept them before they go in.

## 5. Back up the limits that matter
When the result will reach other people, ask for a draft and say plainly that nothing gets sent or published. Remember that a limit in a prompt is a request: writing "read-only" doesn't enforce it. Restrict the worker's access where you can, and check afterwards that nothing changed.

## 6. Read it as the worker
Before handing it over, read the prompt knowing only what the worker knows. Could you start, handle a case it doesn't mention and tell when you're done? Look for a fact you would have to guess, a step that makes a choice the worker could make better, and a decision I never made.
