---
name: start
description: Starts the first task of a new project (write the product vision and the first roadmap). Use only when the user calls /start.
disable-model-invocation: true
---

Start the first task of this project. Check the reading order of documents in AGENTS.md, then follow the "4.8 First task" steps of knowledge/procedural/TaskRule.md. First ask lightly only one thing: what they want to make. Do not hand over a list of questions at once. After writing the first milestone in the roadmap, and before finishing the task, run `uvx --from git+https://github.com/qazcdesnu/ProjInit@v0.16.0 projinit help setup` and walk the user through the settings. Ask only one thing: keep all defaults or go through them, and ask only the chosen settings one at a time.
