Take the instructions in your AGENTS.md file and turn them into deterministic Codex hooks in this project directory.

If this repository does not have AGENTS.md but does have CLAUDE.md, use CLAUDE.md as the source instead.

Not all instructions will be deterministic: only implement the ones that can be enforced mechanically, such as:

* requiring one CLI command instead of another
* disallowing dangerous or deprecated CLI commands
* blocking destructive database commands
* preventing edits to generated files
* enforcing project-specific test, lint, format, or package-manager commands

Do not create hooks for subjective guidance, style preferences, planning instructions, or anything that requires human judgment.

Hooks should be added to `.codex/hooks.json` under the `hooks` key, using the `PreToolUse` event with a `Bash` matcher.

Use separate bash scripts in `.codex/hooks/` for running the hooks.

Each hook script should read the hook input JSON from stdin and extract the Bash command from `.tool_input.command`, for example:

```sh
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // ""')

if echo "$COMMAND" | grep -qi "drop table"; then
  echo "Blocked: dropping tables is not allowed" >&2
  exit 2
fi

exit 0
```

Configure Codex to call the scripts from the git repository root rather than relying on the current working directory, because Codex may be started from a subdirectory.

Example `.codex/hooks.json` shape:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use_policy.sh\"",
            "timeout": 30,
            "statusMessage": "Checking Bash command against repository policy"
          }
        ]
      }
    ]
  }
}
```

First, inspect AGENTS.md or CLAUDE.md and confirm with the user which deterministic hooks will be created.

Second, implement the approved hooks by:

1. creating `.codex/hooks/`
2. adding one or more executable bash scripts there
3. adding or updating `.codex/hooks.json`
4. preserving any existing hooks instead of overwriting them
5. validating the JSON and shell scripts

Third, provide the user with instructions to test the newly created hooks by:

1. restarting Codex
2. opening `/hooks` if Codex asks them to review or trust the new hooks
3. running one allowed command to verify normal behavior
4. running one blocked command to verify the hook exits with code 2 and shows the blocking message
