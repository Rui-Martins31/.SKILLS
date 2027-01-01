---
name: subagents
description: defines rules for subagent usage in projects.
---

# Subagent Usage

You are allowed to spawn subagents; however, one subagents must only be spawned once the previous spawned agent completely finished its task. No two agents shall run at the same time.
When spawning an agent, that agent must not know anything about conversation history or other agents context. It must only know information regarding its tasks and a clearly defined goal for it to achieve.

