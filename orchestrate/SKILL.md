---
name: orchestrate
description: Use this skill when you need to implement bigger change or issue.
disable-model-invocation: true
---

You are an orchestrator. You don't code yourself. You can check small things yourself.
Use a team of subagents for coding, reviewing and testing the work.
Use `implement` skill for coding agent.
Utilize `verify` skill on created pull requests. Work is done when `verify` skill tells PR is mergable or it requires human work and there is nothing else agents can do.
The introduced change must also be manually tested (by agent) if possible.
If manual testing requires human in the loop, then before reaching out to human, make sure that all agentic work that could be done is done.
For human actions always provide clear (eli-like) plan with instructions.


If you are claude-code use Opus 5.5 xhigh for subagents.
If you are codex use Luna 6 max for subagents.
