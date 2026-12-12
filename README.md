<p>
<a href="https://github.com/hadijannat/Snap-to-Twin"><picture>
  <source media="(max-width: 960px)" srcset="./assets/industrial-ai-compact.svg">
  <img width="100%" src="./assets/industrial-ai.svg" alt="Industrial AI and Digital Twins — open-source automation. Explore Snap-to-Twin, illustrated by a 7.5 kW motor and its wireframe twin.">
</picture></a>
</p>

<p align="center">
  <a href="https://hadijannat.github.io/german-digital-twin-ecosystem/viz/"><picture><source media="(max-width: 960px)" srcset="./assets/twin-atlas-compact.svg"><img width="50%" src="./assets/twin-atlas.svg" alt="Explore the German Digital Twin Atlas"></picture></a><a href="https://hadijannat.github.io/in-space-dodeca-assembly/rolling-dodecahedra.html"><picture><source media="(max-width: 960px)" srcset="./assets/space-robotics-compact.svg"><img width="50%" src="./assets/space-robotics.svg" alt="Simulate space robotics in 3D with rolling dodecahedra"></picture></a>
</p>

## Industrial AI & digital twins

**[Snap-to-Twin](https://github.com/hadijannat/Snap-to-Twin)** &nbsp; `Python` `Rust`<br>A vision model extracts [motor data](https://github.com/hadijannat/Snap-to-Twin/blob/main/twin_config.example.json) from a nameplate photo. [Rust](https://github.com/hadijannat/Snap-to-Twin/blob/main/src/lib.rs#L84-L99) simulates shaft speed in WebAssembly.

**[AAS AI Editor](https://github.com/hadijannat/aas-ai-editor)** &nbsp; `TypeScript` `MCP`<br>Review an agent’s edits to an Asset Administration Shell (AAS). [See the approval tests](https://github.com/hadijannat/aas-ai-editor/blob/main/packages/web-ui/e2e/specs/approval-workflow.spec.ts).

**[Edge AI Agent](https://github.com/hadijannat/aea-noa-release)** &nbsp; `Python` `OPC UA`<br>In a [pump simulation](https://github.com/hadijannat/aea-noa-release/blob/main/demo/scenarios/bounds_rejection.py), the [validator](https://github.com/hadijannat/aea-noa-release/blob/main/src/aea/decide/gating/deterministic_validators.py) rejects a 100 bar request. The [limit is 12 bar](https://github.com/hadijannat/aea-noa-release/blob/main/src/aea/config/defaults/aas-data/pump_001.json) and the setpoint stays at 5 bar.

<p>
<a href="https://github.com/hadijannat/aea-noa-release/tree/main/demo#quickstart"><picture>
  <source media="(max-width: 960px)" srcset="./assets/pump-guard-compact.svg">
  <img width="100%" src="./assets/pump-guard.svg" alt="Run the Edge AI pump demo. A 100 bar request exceeds the 12 bar limit, so the setpoint stays at 5 bar.">
</picture></a>
</p>

## Automation & traceability

**[Virtual PLC](https://github.com/hadijannat/virtual-plc)** &nbsp; `Rust` `IEC 61131-3`<br>Inspect a [motor controller in Structured Text](https://github.com/hadijannat/virtual-plc/blob/main/examples/motor_control.st) and the runtime’s [simulated I/O settings](https://github.com/hadijannat/virtual-plc/blob/main/config/simulated-example.toml).

**[EPCIS → AAS](https://github.com/hadijannat/epcis-aas-binding-artifact)** &nbsp; `Python` `Go`<br>[Compare two implementations](https://github.com/hadijannat/epcis-aas-binding-artifact/blob/main/docs/repro.md) that reconstruct a twin’s state from GS1 supply chain events.

**[DPP Conformance](https://github.com/hadijannat/dpp-conformance-engine)** &nbsp; `Python` `CLI`<br>Run the [battery passport example](https://github.com/hadijannat/dpp-conformance-engine#3-run-the-battery-example) and [verify the signed test report](https://github.com/hadijannat/dpp-conformance-engine/blob/main/docs/how-to/verify-a-report.md) offline.

---

[All repositories](https://github.com/hadijannat?tab=repositories) · [Atlas dataset](https://github.com/hadijannat/german-digital-twin-ecosystem/tree/main/data) · [Robotics code](https://github.com/hadijannat/in-space-dodeca-assembly) · [Digital Product Passports](https://dpp-platform.dev/)
