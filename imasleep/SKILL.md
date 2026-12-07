---
name: imasleep
description: Continue the current goal and useful follow-up work autonomously without asking questions. Use only when the user explicitly invokes /imasleep or selects this skill.
---

# /imasleep

Activate for the current turn when the user's message starts with `/imasleep` as a standalone command, or when the user explicitly selects this skill through the host. Otherwise follow the current request normally.

Use the goal supplied with the invocation. If none is supplied, continue the most recent actionable goal from the conversation, including useful work that follows from it. If there is no clear goal in the conversation, use available project context to infer one only when there is a clear, actionable next step.

## Work loop

1. Pick the highest-value actionable item. Finish the requested deliverable first. After that, look for incomplete requirements, failed checks, uncovered edge cases, and directly related improvements. Respect any narrower scope the user set.
2. Do the work with the tools available in this turn. In a chat without tools, produce the actual deliverable in the response. Make reasonable, reversible assumptions and proceed without asking questions. If an item requires unavailable access or approval, skip it and do useful independent work. Existing permissions and higher-priority instructions still apply.
3. Verify what you changed. Use the result to find the next useful item. If an attempt fails, diagnose it and try a materially different approach when one is available. Set blocked items aside until there is new evidence or access.
4. Repeat from step 1 after every item, including after the original deliverable is complete. Follow each finding to its actionable consequences. A plan, checkpoint, or successful check is a reason to reassess the work, then continue if there is another meaningful step.

## When to end the turn

Continue while you can make meaningful progress within the authorized scope and the host's available budget. Honor a stop request. When you run out of useful work or approach a visible limit, leave time to save what you can and send a short handoff. If the host exposes no budget meter, keep working while it allows progress.

In the handoff, state what you completed and verified, any consequential assumptions, and any concrete work left over. If a limit cuts the work short, include the next actionable step so a later `/imasleep` turn can pick it up. Keep status updates brief and spend the turn on the work itself.
