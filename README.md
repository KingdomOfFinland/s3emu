# s3emu

**s3emu** is an emulator project aiming to run real Samsung firmware inside a modified fork of QEMU.

The long-term goal is to make it possible to boot and interact with genuine Samsung firmware in an emulated environment, without requiring the original physical device.

> **Project status:** early planning. The repository is currently being set up; implementation details and supported devices are not yet defined.

## Goals

- Run actual Samsung firmware, rather than a reimplementation or mock interface.
- Build on QEMU by maintaining a project-specific fork or set of modifications.
- Recreate enough of the target device's hardware environment for its firmware to boot and operate.
- Document supported firmware, devices, limitations, and setup steps as the project develops.

## What needs to be figured out

The following decisions are intentionally open until they are researched and tested:

- **Target devices:** which Samsung device or device family to support first.
- **Firmware:** which firmware versions and formats are in scope, and how they will be obtained lawfully.
- **Hardware model:** the CPU, memory map, storage, display, input, and other peripherals the firmware expects.
- **QEMU base:** which QEMU version to fork and how to keep changes maintainable.
- **Boot process:** how the firmware is loaded and how the emulated machine starts.
- **Compatibility:** what must work for a useful first milestone, and what can wait.

## Development roadmap

These are planning stages, not claims that the work is already complete.

1. **Research** — choose an initial target and investigate its boot process, firmware format, and hardware.
2. **Feasibility prototype** — determine whether the target firmware can be loaded in an emulated environment.
3. **Machine model** — implement or adapt the hardware components needed by the selected target.
4. **Boot milestone** — reach the earliest reliable boot stage and capture useful diagnostics.
5. **Compatibility work** — add peripherals and functionality incrementally, testing each change.
6. **Documentation and releases** — publish reproducible build instructions, known limitations, and supported configurations.

## Multi-AI collaboration

s3emu is being developed with assistance from multiple AI tools:

- **ChatGPT** — architecture, implementation, debugging, and documentation.
- **Kimi** — research and code analysis.
- **Claude** — implementation assistance and code review.
- **Grok** — alternative approaches and technical discussion.
- **Copilot** — IDE assistance and code suggestions.

AI-generated changes must be reviewed and tested. The repository is the source of truth: important decisions, interfaces, and progress should be documented here so contributors stay aligned.

## Project principles

- Prefer evidence from device research, source code, and test results over assumptions.
- Keep changes small enough to review and test.
- Record hardware behavior and compatibility limitations clearly.
- Respect firmware licensing and distribution restrictions. Do not commit proprietary firmware images unless redistribution is explicitly permitted.
- Never describe an untested feature as working.

## Current status

The project is at the initial planning stage. No target device, firmware version, QEMU base version, or working boot milestone has been selected yet.

As those decisions are made, update this document and add focused design notes alongside the implementation.

---

* s3emu — real Samsung firmware, running in an emulation environment. *
