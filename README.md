# auto-continue

`auto-continue` is a small opt-in wrapper for interactive AI agent CLIs.

It runs an agent command for you and watches the terminal output. If the agent
prints a reset, usage, token, or rate-limit prompt that asks you to type
`continue`, the wrapper types `continue` and presses Enter.

It only does this for the command you start through the wrapper.

## What it is for

Use this when an agent CLI sometimes pauses with a message like:

```text
You have reached a usage limit. Type continue after the reset.
```

or:

```text
Enter continue to keep going.
```

Instead of sitting there waiting to type `continue`, run the agent through this
wrapper.

## What it does

1. Starts the agent command you give it.
2. Watches that command's terminal output.
3. Looks for simple reset, usage, token, rate, or limit prompts.
4. Types `continue` followed by Enter when it sees one.
5. Keeps the session interactive.
6. Exits when the agent exits.

## What it does not do

- It does not run in the background.
- It does not affect all agent sessions.
- It does not modify your shell.
- It does not modify your agent config.
- It does not bypass provider limits.
- It does not create more quota.
- It does not answer normal questions from the agent.
- It does not start unless you run it.

## Basic usage

From this directory:

```sh
./auto-continue codex
```

For another agent:

```sh
./auto-continue claude
```

For Agent:

```sh
./auto-continue agent
```

For Agy:

```sh
./auto-continue agy
```

For Kiro CLI:

```sh
./auto-continue kiro-cli
```

For any agent command with arguments:

```sh
./auto-continue my-agent-cli --some-flag value
```

Everything after `./auto-continue` is treated as the agent command.

## Examples

Run Codex:

```sh
./auto-continue codex
```

Run Codex with arguments:

```sh
./auto-continue codex --model gpt-5
```

Run Claude:

```sh
./auto-continue claude
```

Run Agent:

```sh
./auto-continue agent
```

Run Agy:

```sh
./auto-continue agy
```

Run Kiro CLI:

```sh
./auto-continue kiro-cli
```

Run another CLI:

```sh
./auto-continue opencode
```

Run Aider:

```sh
./auto-continue aider --model some-model
```

## Optional install

Right now the script works from this directory.

If you want to use it from anywhere, put it somewhere on your `PATH`.

For example:

```sh
install -m 755 auto-continue /opt/homebrew/bin/auto-continue
```

Then run:

```sh
auto-continue codex
```

or:

```sh
auto-continue claude
```

or:

```sh
auto-continue agent
```

or:

```sh
auto-continue agy
```

or:

```sh
auto-continue kiro-cli
```

## Requirements

This script uses `expect`.

On macOS, `expect` is usually already installed at:

```sh
/usr/bin/expect
```

You can check with:

```sh
which expect
```

## Why it is opt-in

Automatic typing should be limited to sessions where you explicitly want it.

That is why this wrapper requires you to run:

```sh
auto-continue <agent-command>
```

It will not attach to existing terminals or existing agent sessions.

## How the matching works

The script looks for output containing words such as:

- `reset`
- `rate`
- `usage`
- `token`
- `limit`
- `continue`

It also catches simpler prompts like:

```text
Type continue
```

or:

```text
Enter continue
```

The matching is intentionally simple so it is easy to edit.

## If your agent uses different wording

Open `auto-continue` and add another pattern in the `expect` block.

The part that sends the response looks like this:

```tcl
send -- "continue\r"
```

That means:

```text
type continue and press Enter
```

## Disable it

Do not use the wrapper.

Run your agent directly:

```sh
codex
```

or:

```sh
claude
```

There is nothing else to turn off.
