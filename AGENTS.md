# Agent contract

Read `CODEX_START_HERE.md`, [factory validation role](docs/FACTORY_ROLE.md), and the
documents they link before editing. Git is canonical for source and configuration.
Never edit Rojo-owned `Script.Source` through Studio. Run `./scripts/verify.sh`
before committing, then build with Rojo and validate gameplay through Roblox Studio
MCP. Never describe runtime work as verified unless the Studio playtest was actually
performed.

This repository validates reusable factory/template changes; it is not an ongoing
product game. Require evidence from real consumer friction before adding shared
machinery, and prefer the smallest reusable control.

Keep server authority for inventory, currency, purchases, and cooldowns. Do
not add dependencies or publish a place without human approval.
