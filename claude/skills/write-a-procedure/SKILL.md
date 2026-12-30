---
name: write-a-procedure
description: Write or improve a CorinaAI procedure. Use when the person describes a kind of customer enquiry the AI agent should handle.
---

# Write a procedure

A procedure tells the AI agent what to do for one kind of enquiry. It has these parts:

- **When to use** (`trigger`): one sentence that names the enquiry, such as "The customer wants to move a booking."
- **General instruction** (`instruction`): what the AI agent does in every case, up to 4,000 characters.
- **Steps:** each step is a condition and an instruction. For each reply, the AI agent follows the step that fits best. It judges the condition from the conversation alone, before any search or action runs, so a condition can't depend on a result. Put what depends on a result in the instruction.
- **Fallback:** what the AI agent does when no step fits. Usually it hands the conversation to a person.

In an instruction, `{{docs}}` searches the team's knowledge, and `{{action:<toolkit>/<ACTION>}}` runs an action of a connected app. `list_actions` returns the actions. An app must be connected with `connect_app` first.

1. Ask what the enquiry is, what the AI agent should do, and when it should hand off.
2. Call `list_procedures`. If a procedure already covers it, improve that one with `update_procedure`.
3. Show the procedure before you create it. Create it with `create_procedure`. A new procedure is off.
4. Turn it on with `set_procedure_on` only when the person asks.
