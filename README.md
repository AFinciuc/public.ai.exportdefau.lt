# exportdefault open skills

Skills for [Claude Code](https://code.claude.com).

These are the skills I use on my own projects, with my own interpretation. Take them as a direction, not a standard: fork the repo or write your own version with what you learn.

The examples in `say-it-once` won't always give you what you expect. They point away from sloppy taglines and from instructions that are obvious, unnecessary or already said by the interface, like a line under a button that repeats the button.

```bash
claude plugin marketplace add exportdefau-lt/public.ai.exportdefau.lt
claude plugin install exportdefault-open@exportdefault-open
```

| Skill | Use it to |
| --- | --- |
| `say-it-once` | Write copy, docs and replies that say each thing once |
| `build-in-slices` | Build in thin, verified, committed slices |
| `architecture` | Decide the stack, data model and flows before building |
| `design` | Design and review interfaces |
| `base-design` | Set up a project's design system |
| `setup-mcp` | Add or audit a remote MCP server |

Invoke them as `/exportdefault-open:<skill>`. The skills are opinionated defaults. Change them to fit your team.

Licensed under MIT. `build-in-slices` is distilled from [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT).
