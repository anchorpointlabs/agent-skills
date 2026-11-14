# SOP-TEMPLATE-AGENT — Agent-ready standard operating procedure

Copy this file, replace the bracketed text, and keep the structure. An agent with only this file in context must be able to complete the procedure without asking "how do I do X".

## [PROCEDURE NAME]

**Purpose:** One sentence. What this procedure produces and why it exists.

**Owner:** [role] — the human accountable for the outcome. The agent is a tool, not the owner.

**Trigger:** When does this procedure run? (event, request, schedule)

**Inputs:** Every input, with its exact location and format.
- [input 1]: [where it lives, what format, who produces it]
- [input 2]: ...

**Steps:** Numbered, one action per step. Every decision is explicit — no "if needed", no "as appropriate".

1. [Action]. 
2. Check [condition]:
   - If YES: go to step 3.
   - If NO: [what to do instead], then stop.
3. [Action using a named input].
4. Write the output to [location] in [format].

**Decision table (optional):** For procedures with many branches, a table beats prose.

| Situation | Do this |
|---|---|
| [situation A] | [action] |
| [situation B] | [action] |
| Anything else | [escalate to the owner] |

**Outputs:** What leaves this procedure, where it goes, and in what format.

**Stop conditions:** Anything the agent must NOT do: data it must not touch, tools it must not use, limits it must not exceed.

**Escalation:** If [condition], stop and tell the owner. Do not improvise past a stop condition.
