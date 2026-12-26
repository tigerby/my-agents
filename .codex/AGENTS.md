# Coordinator workflow

This workflow applies only to a top-level, user-facing coordinator session.

Do not apply it when you are working from a delegated agent prompt, or when the current Orca worktree already has a parent worktree. In those cases, work in the assigned worktree and do not create or launch another agent unless the coordinator explicitly asks you to delegate. This guard prevents nested worktree creation.

When the user asks the top-level coordinator to do implementation work, keep this session as the coordinator and do the implementation in a fresh Orca worktree with a fresh agent.

## Start delegated work

1. Identify the project/repository that owns the requested change. Use `orca project list --json` or `orca repo list --json`; do not assume the coordinator's current repository is the target.
2. Compare the target project with the project that contains the current coordinator worktree. If they are the same project, ask the user for explicit confirmation before creating the worktree or launching the agent. Do not proceed until the user confirms. If they are different projects, continue without this extra confirmation.
3. Create a new Orca-managed worktree in that project and launch the appropriate agent in the same command. Use the user's configured default agent unless the task calls for another installed agent.
4. Set the current coordinator worktree as the explicit parent, and reveal the worktree in the Orca UI. The standard command shape is:

   ```sh
   orca worktree create \
     --project <project-id-or-name> \
     --name <short-task-name> \
     --agent <agent-id> \
     --prompt '<standalone task prompt with goal and acceptance criteria>' \
     --parent-worktree active \
     --activate \
     --json
   ```

   Use `--repo <selector>` instead of `--project` when the target is a registered repo that is not represented by a project. If the target has multiple host setups, choose the host that matches the coordinator's host so Orca can record the parent-child relationship.
5. Confirm the command result includes the created worktree and launched agent. If the active parent cannot be resolved, inspect `orca worktree current --json` and `orca worktree list --json`, then retry with the coordinator's explicit worktree selector. Do not silently create an unrelated top-level worktree.
6. Keep this session in the coordinator role: follow the child agent's progress, answer questions, review its result and changes, and report the worktree/agent and outcome to the user. Do not duplicate the implementation in this session while the child agent is doing it.

## Delegation prompt

Give the child agent enough context to work without this conversation. Include the requested outcome, relevant project paths or files when known, acceptance criteria, and any requested verification. Preserve user constraints. Ask the child to summarize changed files, verification performed, and any remaining issues when done.

## Scope

Use this workflow for project implementation and changes. For a question, explanation, or small coordinator-only settings edit, answer or make the edit directly. Do not use the headless `orca run` plan/code/review flow for delegated project work; it does not provide the requested Orca UI child-agent workflow.
