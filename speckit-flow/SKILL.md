---
name: speckit-flow
description: Guide a feature through interactive requirements exploration, planning, task breakdown, and implementation. Use when the user wants the full SDD workflow with human review of the spec and plan.
compatibility: Requires the local Spec Kit skills, Bash, and Python 3
---

# Feature workflow

Read [workflow.yml](workflow.yml) and execute its steps in order. In the current Pi conversation, load each listed skill from `../<skill>/SKILL.md` relative to this skill directory, and apply its instructions to the current feature. Use the project configuration at `../_shared/config/project.json`.

1. Take the feature description or existing feature directory from the user. For a vague idea, offer scenarios and options, and ask one useful question at a time. Draft a spec once there is enough context and identify any remaining open decisions. The flow owns the review and questioning loop. Let the specify stage return a draft with open questions instead of insisting on decisions before review.
2. Before each skill step, check its required input files. After the first step, bind this run to its absolute feature directory. Pass it as `SPECIFY_FEATURE_DIRECTORY` on each subsequent shell command that needs it. Verify the declared output exists in that directory and the stage actually completed its work before proceeding. If the stage fails, stop and report the blocker.
3. At a review step, show the draft path, summarize decisions and open questions, and end the turn. Advance only when the user explicitly approves the current draft. A rejection ends this run and leaves its drafts in place. Questions, edit requests, and explorations keep the current review open. After changing the draft, keep the review open and present it again. If a decision is needed to proceed, discuss it at the review and record the resolution in the draft before asking for approval.
4. At spec review, use the configured clarification skill when focused questions would help. At plan review, explain unfamiliar techniques, compare approaches, and run a small experiment if requested. Write confirmed product decisions to `spec.md`, technical choices to `plan.md`, and reusable experiment results to `research.md` when useful. If a plan discussion changes an approved requirement, return to spec review and regenerate or revise the plan after that approval. Present the revised plan for approval before generating tasks.
5. After implementation, report completed work and verification. The user can invoke `speckit-converge` independently to check for remaining work.

Keep the current step, feature directory, and approvals in the conversation. Each approval applies to the draft just reviewed. If the user asks to explore before drafting or at a review, stay in the current stage until they are ready. Same-session continuation uses the reviewed draft and the recorded stage.
