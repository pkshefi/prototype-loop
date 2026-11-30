# Prototype Loop

[![skills.sh](https://skills.sh/b/pkshefi/prototype-loop)](https://skills.sh/pkshefi/prototype-loop)
[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](./LICENSE)

Publish versions, collect annotations, set up local tests, synthesize feedback, and generate research reports entirely from local files.

> Made by **Mohammed Shafeeq (Mosh)** · [mosh.fyi](https://mosh.fyi) · [@pkshefi](https://github.com/pkshefi)

## Install

One command installs globally across every supported agent:

```bash
npx skills add pkshefi/prototype-loop --skill proto-publish -g
npx skills add pkshefi/prototype-loop --skill proto-feedback -g
npx skills add pkshefi/prototype-loop --skill proto-test-setup -g
npx skills add pkshefi/prototype-loop --skill proto-synthesize -g
npx skills add pkshefi/prototype-loop --skill proto-research-report -g
```

Omit `-g` to install only in the current project. Add `-a <agent>` to target one
agent, for example `-a claude-code`, `-a opencode`, `-a codex`, or `-a cursor`.

### Manual install

Copy the relevant `skills/<name>/` folder into your agent's skills directory.
Global paths: `~/.claude/skills/` for Claude Code, `~/.agents/skills/` for most
other agents. OpenCode also reads `~/.opencode/skills/`.

## Usage

Run the loop from your agent:

> "/proto-publish ./Build/checkout"
> "/proto-feedback checkout --save"
> "/proto-test-setup checkout"
> "/proto-research-report checkout"
> "/proto-synthesize checkout"

## Included skills

| Skill | Purpose |
| --- | --- |
| `proto-publish` | See `skills/proto-publish/SKILL.md` |
| `proto-feedback` | See `skills/proto-feedback/SKILL.md` |
| `proto-test-setup` | See `skills/proto-test-setup/SKILL.md` |
| `proto-synthesize` | See `skills/proto-synthesize/SKILL.md` |
| `proto-research-report` | See `skills/proto-research-report/SKILL.md` |

## License

MIT. No credentials, API keys, or network services are required.
