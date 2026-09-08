---
name: quest-loop
description: "Use when building Meta Quest 3 VR games or apps."
version: 1.0.0
---

# Quest Loop

One command runs the whole sim-first Quest 3 loop: `quest`.

```bash
quest status              # toolchain health: Unity+Android, sim, MCP, skills
quest docs "<query>"       # search Meta Quest docs (via metavr)
quest asset "<query>"      # search Meta 3D asset library, GLB/FBX URLs
quest sim                 # boot XR Simulator + XROperator agent channel
quest build <dir>         # verify a Unity project dir is Quest-ready
```

Route deeper needs to installed skills, don't re-solve here:

- New project / port / SDK integration → `hz-new-project-creation`, `hz-unity-meta-core-sdk`
- UI, MRUK, passthrough, face tracking → matching `hz-unity-*` skill
- Perf / debug → `hz-perfetto-debug`, `hz-vr-debug`, `hz-unity-code-review`
- Full CLI reference → `metavr-cli` skill; command groups via `metavr --help`
- Store submission → `hz-store-submit`

Sim-first defaults: no headset required. `quest status` failing on any line
is the fix-before-coding signal — repair the toolchain, not the project.
