# custos-base

Foundation of the Custos drone stack: **bringup, shared configuration, and the essentials** every other part depends on. ROS2 Lyrical on Ubuntu 26.04.

Part of the [Custos](https://github.com/ncku-custos) drone software project.

## Approach

Start minimal, add when needed. Capabilities and features begin life as packages **here**, and move to their own repo only once they earn it (independent release cadence, separate visibility, or heavy optional dependencies). CI, devcontainer, and release tooling are deferred until there's something that needs them.

## Locked decisions (the few things expensive to change later)

- **License: Apache-2.0.** Changing it later needs every contributor's consent.
- **Public from day one.** History is permanent — no secrets, ever. Per-drone identity/calibration data stays out of git.
- **LFS before binaries.** Add the pattern to `.gitattributes` *before* committing any matching binary; otherwise it lands in pack history and needs a rewrite to remove.
- **NOVATEK isolation.** The proprietary sensor-SDK wrapper lives in a separate **private** repo (created when the SDK is actually integrated). Public packages depend only on the shared message interfaces — never on the wrapper.

## Layout (emerges as needed — nothing pre-created)

- `bringup/` — system-composition launch files
- `config/` — shared lint, params, and tool configs
- `interfaces/` — ROS2 msg/srv/action (the wire contract)

Nothing is built yet beyond this scaffold.
