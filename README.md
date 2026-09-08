# quest — sim-first Meta Quest 3 creator loop in one command

```bash
npm install -g @remylovelogiciai/quest
quest status              # toolchain health: Unity+Android, sim, MCP, skills
quest docs "<query>"      # search Meta Quest docs (via metavr)
quest asset "<query>"     # search Meta 3D asset library, GLB/FBX URLs
quest sim                 # boot XR Simulator + XROperator agent channel
quest build <dir>         # verify a Unity project dir is Quest-ready
quest update              # update metavr to latest
```

## Prerequisites

- Node.js 18+
- [metavr](https://developers.meta.com/horizon/essentials/ai-tooling-mcp) (`npm install -g metavr`)
- Unity 6000 LTS with Android Build Support (Headless: `Unity\ Hub -- --headless install-modules --version 6000.6.0f1 -m android --cm`)
- Meta XR Simulator (`metavr tools install xrsim xroperator`)

## Agent skill

Pairs with the `quest-loop` skill (routes deeper work to Meta's `hz-*`
skills + `metavr-cli`). See `SKILL.md`.

License: Apache-2.0
