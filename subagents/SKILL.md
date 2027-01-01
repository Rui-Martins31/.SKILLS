---
name: subagents
description: Defines rules for subagent usage in projects.
---

# Subagent Usage

You are allowed to spawn subagents; however, one subagents must only be spawned once the previous spawned agent completely finished its task. No two agents shall run at the same time.
When spawning an agent, that agent must not know anything about conversation history or other agents context. It must only know information regarding its tasks and a clearly defined goal for it to achieve.

# Separation of Concerns

In all sessions there shall be:
1. 2 agents responsible for documentation. The first agent must read and interpret the user's prompt and document everything. The second agent shall be spawned after the first and must review the documentation produced by the first against the user's prompt.
2. 1 agent for each feature or task. No two agents implement the same feature and there shall not be an agent that implements more than one feature.
3. 2 agents to test the features. The first agent follows the rule established in skill `testing`. The second agent shall check if all the tests suggested and implemented by the first make sense, and if new tests should be added.