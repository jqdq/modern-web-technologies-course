---
# name — optional display label. The skill ID is the directory name
# (`skill-demo`), not this line. Keep the label short.
name: Skill demo

# description — required for the model to discover the skill. The model sees
# this line in every session, so write the trigger, not a summary of the body.
# Start with "Use when ..." and name the task in the user's words.
description: Demonstrate how an OpenCode skill is structured. Use when the user asks what a skill is, how to write one, or wants a SKILL.md scaffold.

# Optional: hide the skill from the model's catalog. It can still be loaded
# explicitly by ID. Uncomment one spelling (they are equivalent).
# metadata:
#   opencode/autoinvoke: false
# disable-model-invocation: true

# Optional portability fields. OpenCode V2 accepts them but does not interpret
# them; keep them if the same file also targets other harnesses.
# license: MIT
# compatibility: opencode>=2
---

# Skill demo

This is a scaffold, not a live procedure. When asked to demo it, explain the
sections below and offer to copy it for a concrete task. Do not run the
placeholders as if they were a real procedure.

## When to use

One paragraph: the task, the situation, and the inputs that make this skill the
right tool. Repeat the trigger from `description` with more detail.

## Inputs

- What must exist before the first step: a file, a URL, a branch, a command.
- What to ask for when it is missing.
- What to do when it is empty, huge, or invalid.

## Procedure

1. First step. Name the tool or command.
2. Second step. Say what to read and which decision to make.
3. Third step. Say what to produce and where to put it.

Keep the steps in order and short enough for the model to follow in one pass.

## Constraints

- What must never happen: secrets in output, force-push, edits to generated files.
- What must always happen: run the check, ask before deleting.
- What is out of scope, so the model does not wander.

## Failure modes

- Command fails: read the error, fix once, then stop and report.
- Input is ambiguous: ask one question, do not guess.
- Skill does not apply: say so and continue without it.

## Done

- The command output or artifact that proves it worked.
- What to report: result, evidence, and anything left open.

## Example

Input: ...
Output: ...
