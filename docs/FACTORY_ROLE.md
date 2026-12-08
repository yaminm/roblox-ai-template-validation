# Validation repository role in the game factory

This repository is a reusable-harness validation lab, not a product game and not the
factory control plane.

Use it to challenge changes that are candidates for the shared Roblox game-development
line: repository setup, verification, Studio/MCP practices, security/authority rules,
tooling, and other behavior that should work across fresh consumers.

Crystal Rush is retained as a concrete validation workload. It is not a product roadmap.

## Promotion rule

A game-specific solution should not move into the template merely because it worked in
one game. Promote a capability here when one or more of these is true:

- another consumer needs the same capability;
- a repeated factory intervention points to the same root cause;
- the issue is a high-severity safety/correctness gap common to games;
- measured cost clearly justifies a reusable control.

When validating a factory/template proposal:

1. state the reusable failure or friction being addressed;
2. show evidence from the game(s) that exposed it;
3. implement the smallest reusable change;
4. verify the harness locally/CI;
5. exercise a fresh or representative consumer;
6. perform Studio runtime acceptance when behavior/tooling requires it;
7. report new complexity and migration cost as well as benefits.

Do not use this repository to pre-build speculative orchestration, persistence,
analytics, asset, or multi-agent frameworks.

The canonical factory vision/roadmap/metrics live in
`yaminm/roblox-ai-game-template/docs/FACTORY_*.md`.
