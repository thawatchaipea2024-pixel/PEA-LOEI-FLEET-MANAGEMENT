# Third-party skills

Skills copied into `.claude/skills/` from public GitHub repositories, pinned to the
commits below. Only the skill files were copied: the plugins' hooks, MCP servers and
background services were left out on purpose. Each copied folder keeps its upstream
LICENSE file.

| Skill(s) | Source | Commit |
|---|---|---|
| `caveman`, `cavecrew`, `caveman-compress`, `megacave`, `ultracave` | https://github.com/JuliusBrussee/caveman (`plugins/caveman/skills`) | c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97 |
| `graphify` | https://github.com/safishamsi/graphify (`skills/graphify`) | eb02e19fdc098cae53fec3b65788902c29dd61a1 |
| `understand*` (10 skills, symlinked from `.claude/vendor/understand-anything-plugin`) | https://github.com/Lum1104/Understand-Anything (`understand-anything-plugin`, without `hooks/`) | 516b0e604e01bb5c36d19b772bbbc59be7e9217c |
| `last30days` | https://github.com/mvanhorn/last30days-skill (`skills/last30days`, without demo `assets/`) | 92a979592457a96f6f4a009c98bc17d135bc2531 |
| 26 engineering skills (`interview-me`, `spec-driven-development`, `planning-and-task-breakdown`, ...) plus `references/` | https://github.com/addyosmani/agent-skills (`skills/`, `references/`) | 57d90c8b288b6d87787e6451f24af6e095ef4488 |

## Notes

- `caveman-stats` was not copied: it works only through the plugin's hooks.
- `megacave` and `ultracave` run only when called as `/megacave` or `/ultracave`.
- `graphify` installs the `graphifyy` Python package with `uv` or `pip` the first time it runs.
- `understand` builds its Node packages with `pnpm` (Node 22+, pnpm 10+) inside
  `.claude/vendor/understand-anything-plugin` the first time it runs.
- `last30days` needs Python 3.12+. It can use API keys, and it reads browser cookies
  (X, Reddit) only after asking and getting consent.
- To update a skill, copy it again from its source and change the commit in this table.
