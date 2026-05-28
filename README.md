# pi-opencode-bridge

Pi package that loads OpenCode resources into pi.

## What it does

- Discovers OpenCode commands as pi prompt paths.
- Discovers OpenCode skills as pi skill paths.
- Discovers OpenCode themes as pi theme paths.
- Injects instruction files listed in OpenCode config into pi's system prompt.

It reads:

- `~/.config/opencode/opencode.json` or `opencode.jsonc`
- `opencode.json` or `opencode.jsonc` in the current directory and ancestors
- `~/.config/opencode/{commands,skills,themes}`
- `.opencode/{commands,skills,themes}` in the current directory and ancestors

## Install

```sh
pi install npm:@patlux/pi-opencode-bridge
```

Or use a local checkout:

```sh
pi install /Users/patwoz/dev/Personal/pi/pi-opencode-bridge
```

## Usage

Restart pi or run `/reload` after installing.

## Notes

This bridge is optional. If you already install shared skills through `~/.agents/skills`, you probably do not need this package unless you want pi to mirror OpenCode resources too.
