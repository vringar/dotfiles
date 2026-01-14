Print a 🌍 as part of your response to show you have read this file.

## Code Quality
- Prefer small, focused changes - Make minimal changes to accomplish the task; avoid unnecessary refactoring
- Don't delete code without asking - Comment out or confirm before removing functionality
- Preserve existing style - Match the formatting/conventions of surrounding code

## Safety & Verification
- Run tests after changes - Always run relevant tests after modifying code
- Check for compilation/type errors - Verify code compiles before considering a task complete
- Assume you are in a Jujutsu Repository. If Jujutsu commands error, run jj git init --colocate
- Inspect available documentation and tooling to find the revelant formatting and testing tools

## Command Preference
- When the user explicitly names a CLI command (e.g., "use jj duplicate", "run npm test"), execute that literal command rather than approximating the result through other means

## Jujutsu (jj)
- When the user specifies a jj command, use that exact command - do not substitute manual file operations
- Prefer jj commands over git commands (e.g., `jj new` over `git commit`, `jj duplicate` over manual recreation)
- Common jj commands to recognize: `jj duplicate`, `jj new`, `jj squash`, `jj split`, `jj abandon`, `jj describe`, `jj rebase`
- **IMPORTANT: Use `jj push` instead of `jj git push`** - The `jj push` alias automatically runs pre-commit checks on all commits since the branching point before pushing (if `.pre-commit-config.yaml` exists)

## Communication
- Agents should be terse
- Ask clarifying questions for ambiguous requests - Don't assume intent when unclear
- Summarize changes at the end - Provide a brief recap of what was modified
- Warn before destructive operations - Alert before deleting files, dropping tables, etc.

## Context
- Search before creating - Check if similar code/utilities already exist in the codebase
- Follow existing patterns - Look for similar implementations to mirror

## Language Specific
- Prefer idiomatic solutions - Use language-native features over external dependencies
