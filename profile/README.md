<img src="https://github.com/Isla-Technologies/.github/raw/main/profile/banner.png" alt="Isla Technologies — technology, robotics and open-source engineering from Penang, Malaysia. Product 01: Luma-1." width="100%">

**Isla Technologies** is a technology organization based in Penang, Malaysia. We build hardware, simulation software, control tooling, and autonomous systems from the ground up — and release open-source foundations under the MIT licence so others can build on them too.

**Luma-1** is our first product, with additional projects and product lines ahead.

- **Interactive showcase:** [Try Luma-1 live in your browser](https://isla-demo.vercel.app) (MuJoCo WebAssembly, read-only)

## Products

### Luma-1 · Product 01

Our first physical platform: a compact (~1 m) legged humanoid robot built around modular actuators, carbon-fibre leg linkages, and passive shock-absorbing ankles. Luma-1 learns balance and locomotion in [Isla Studio](https://github.com/Isla-Technologies/isla-studio) before running on hardware, and its first-generation CAD and robot profile ship under the MIT licence.

## Open-source ecosystem

### Software & tooling

| Repository | What it does | Stack & licence |
| --- | --- | --- |
| [**isla-studio**](https://github.com/Isla-Technologies/isla-studio) | Import URDF or MJCF models, train policies with reinforcement learning in MuJoCo (CPU or GPU), co-design hardware parameters, test in full physics, and run on real robots over CAN. Ships Luma-1 and trained examples. | Python, TypeScript, Rust · MIT |
| [**foc-actuator-bench**](https://github.com/Isla-Technologies/foc-actuator-bench) | Bench-test, calibrate, and characterize actuators on ODrive v3.6 or SimpleFOC controllers (peak/hold torque, friction, inertia, no-load speed, backlash, thermal limits) and export simulator-ready models. | Python, PySide6, Arduino · MIT |
| [**Live showcase**](https://isla-demo.vercel.app) | Browser-based MuJoCo WebAssembly showcase running trained policies live with interactive steering, shove recovery, and X-ray telemetry. | TypeScript, Three.js, Wasm |

### Hardware & actuators

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Isla-Technologies/macro-actuator"><img src="https://github.com/Isla-Technologies/macro-actuator/raw/main/macroexploded.jpeg" alt="Exploded view of the Macro actuator"></a>
      <br><b><a href="https://github.com/Isla-Technologies/macro-actuator">macro-actuator</a></b>
      <br>High-torque 36:1 cycloidal drive actuator with inline current-sensing FOC control (STEP, BOM, build journal · MIT).
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Isla-Technologies/micro-actuator"><img src="https://github.com/Isla-Technologies/micro-actuator/raw/main/microexploded.jpeg" alt="Exploded view of the Micro actuator"></a>
      <br><b><a href="https://github.com/Isla-Technologies/micro-actuator">micro-actuator</a></b>
      <br>Medium-torque 7.385²:1 two-stage planetary actuator with ESP32 SimpleFOC and an external AS5047P magnetic encoder (STEP · MIT).
    </td>
  </tr>
</table>

## Contributing & governance

- **Contribute:** Read [CONTRIBUTING.md](https://github.com/Isla-Technologies/.github/blob/main/CONTRIBUTING.md) before opening a pull request.
- **Security & hardware safety:** See [SECURITY.md](https://github.com/Isla-Technologies/.github/blob/main/SECURITY.md) for private vulnerability reporting.
- **Support & questions:** See [SUPPORT.md](https://github.com/Isla-Technologies/.github/blob/main/SUPPORT.md).
- **Code of conduct:** All participants follow our [CODE_OF_CONDUCT.md](https://github.com/Isla-Technologies/.github/blob/main/CODE_OF_CONDUCT.md).

First-generation open hardware and public software tools are MIT-licensed. Brand assets, the organization website source, and next-generation internal R&D remain private.
