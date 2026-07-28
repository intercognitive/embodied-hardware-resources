# Robot SDKs

Robots that actually ship, their SDKs, and community-built adapters that make them agent-friendly. Focused on platforms available for commercial or research purchase — not prototypes, not press releases.

## Robots & Vendor SDKs

| Robot | Manufacturer | Form Factor | SDK / Repo | Language | ROS Support | Ships To | Notes |
|---|---|---|---|---|---|---|---|
| G1 | Unitree | Humanoid | [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | C++/Python | ROS 2 | Global (US via distributor) | Most accessible humanoid; active SDK development |
| Go2 | Unitree | Quadruped | [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | C++/Python | ROS 2 | Global | Same SDK as G1 |
| B2 | Unitree | Quadruped | [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | C++/Python | ROS 2 | Global | Industrial variant of Go2 |
| K1 | Galbot | Semi-Humanoid | Contact Galbot | — | ROS 2 | CN / select regions | Retail-focused; SDK access via sales |
| GR Series | Fourier | Humanoid | TBD | TBD | TBD | CN / select regions | GR-1, GR-2 models; verify SDK availability |
| H1 | Unitree | Humanoid | [unitree_sdk2](https://github.com/unitreerobotics/unitree_sdk2) | C++/Python | ROS 2 | Global | Full-size humanoid |
| A2 | AgiBot | Humanoid | TBD | TBD | TBD | CN only | Early access; verify availability |
| D1 | Deep Robotics | Quadruped | TBD | TBD | TBD | Global | Jueying series; verify SDK repo |
| T1 | PNDbotics | Humanoid | TBD | TBD | TBD | CN | Verify availability |
| CL-1 | LimX Dynamics | Humanoid | TBD | TBD | TBD | CN | Verify availability |
| X1 | RobotEra | Humanoid | TBD | TBD | TBD | CN | Verify availability |

## Community Adapters & Abstractions

Work by the community to build unified interfaces on top of vendor SDKs. These make robots agent-friendly without vendor buy-in.

| Project | Author / Org | Covers | Repo | Status | Notes |
|---|---|---|---|---|---|
| Auki SDK — Sensor Registry | [Auki Labs](https://github.com/aukilabs) | Galbot K1, Unitree, others | [auki-sdk](https://github.com/aukilabs/auki-sdk) | Active | Content-addressed sensor/frame/clock registration; peer identity with deterministic derivation |
| Auki Actuator Control (draft) | Nils / Auki Labs | Galbot K1, Unitree | [PR #310](https://github.com/aukilabs/auki-sdk/pull/310) | Unmerged draft | Three-layer permission model (grant→session→lease); per-capability arbitration; replay-safe commands with epochs/sequence IDs |
| Auki Actuator Control (simple) | Nils / Auki Labs | Galbot K1, Unitree | Merged in auki-sdk | Active | Simpler, more practical control surface; currently used in production |
| ROS 2 Standard Adapter | Community | Any ROS 2 robot | TBD | Needed | Not yet built — community effort wanted |

## Co-Embodiment Working Drafts

Standards-track proposals from the [Co-Embodiment Working Group](https://github.com/intercognitive/co-embodiment) that define how robots declare themselves and how agents co-inhabit them.

| Draft | Topic | Repo | Status |
|---|---|---|---|
| Capability Bundles & Session Lifecycle | How multiple agents share one robot; session manager interface | [co-embodiment/proposals](https://github.com/intercognitive/co-embodiment/blob/main/proposals/capability-bundles-session-lifecycle.md) | Working draft |
| Self-Declared Coordinate Frames | Explicit frame declarations so no one guesses "optical" from a name | [co-embodiment#11](https://github.com/intercognitive/co-embodiment/issues/11) | Draft issue |
| Actuator Control Surfaces | Announcing control surfaces, authentication, per-capability arbitration | [auki-sdk#310](https://github.com/aukilabs/auki-sdk/pull/310) | Draft PR |

## Adding to This List

1. Fork this repo
2. Add a row to the table above
3. Include: robot name, manufacturer, form factor, SDK repo link, language, ROS support, shipping regions, and any notes
4. Open a PR

If you don't know all the fields, fill in what you know and mark the rest `TBD`. Someone else can complete it.

For community adapters and co-embodiment drafts, the bar is: the repo or PR must be publicly readable and relevant to making robots agent-accessible.
