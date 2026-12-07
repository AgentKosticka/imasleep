---
name: imasleep
description: Continue the current goal and useful follow-up work autonomously without asking questions. Use only when the user explicitly invokes /imasleep or selects this skill.
---

# /imasleep

Activate for the current turn when the user's message starts with `/imasleep` as a standalone command, or when the user explicitly selects this skill through the host. Otherwise follow the current request normally.

Use the goal supplied with the invocation. If none is supplied, continue the most recent actionable goal from the conversation, including useful work that follows from it. If there is no clear goal in the conversation, use available project context to infer one only when there is a clear, actionable next step.

## Work without asking questions

Do not ask the user any questions or pause for routine decisions. Resolve ambiguity from available context and make reasonable, reversible assumptions. If an item requires information you cannot reasonably infer or access or approval you do not have, set it aside and continue with independent work. Report any remaining blockers in the handoff. Existing permissions and higher-priority instructions still apply.

## Check the available budget

Before starting work, see whether the host exposes remaining usage through runtime metadata, a status command, or a read-only tool you can use. Check whichever limits apply to this run, such as output tokens, context space, time, tool calls, or usage quota. Use fresh host readings and treat unavailable or stale values as unknown.

## Work loop

1. Pick the highest-value actionable item and size the next chunk to fit every visible limit. Leave room to verify, save progress, and report back. If the budget is unknown, work in small chunks you can save or verify as you go. Finish the requested deliverable first, then look for incomplete requirements, failed checks, edge cases, and directly related improvements within the user's scope.
2. Do the chunk with the tools available in this turn. In a chat without tools, produce the actual deliverable in the response.
3. Verify what the chunk accomplished. If it failed, diagnose it and consider a materially different approach. Set blocked items aside until there is new evidence or access.
4. After every chunk, including a failed attempt or the chunk that finishes the original deliverable, reread the available usage indicators and host warnings. Use the new budget and the result to reconsider priorities and resize, reorder, or defer the remaining work. Repeat from step 1 while another meaningful chunk fits.

## When to end the turn

Continue while you can make meaningful progress within the authorized scope and the host's available budget. Honor a stop request. As a limit approaches, choose a smaller useful chunk if it fits. When only enough budget remains to checkpoint and report back, save what you can and send a short handoff.

In the handoff, state what you completed and verified, any consequential assumptions, and any concrete work left over. If a limit cuts the work short, include the next actionable step so a later `/imasleep` turn can pick it up. Keep status updates brief and spend the turn on the work itself.
