# Progress

## 2026-12-08 — Repository established and upstream interface confirmed

### Repository

Created the initial project record in `incus-skills/hermes-incus`.

### Investigation

Inspected the upstream Hermes Agent repository at `main`, commit `9dcc0aec470f261d7f37eef53428b0532c01d0e4`.

Confirmed:
- Hermes has a published `TerminalEnvironmentProvider` ABC in `agent/terminal_env_provider.py`.
- Providers register through `ctx.register_terminal_environment_provider()`.
- The terminal backend factory routes non-built-in backend names to plugin providers.
- The provider contract affects terminal, file, code, lifecycle, cwd/path and optional stream integration.
- The terminal provider environment object is in-process; the documented host-isolated plugin mode cannot carry it.
- A first-party external Singularity/Apptainer plugin exists and provides a concrete implementation precedent.
- Hermes contribution policy favours standalone repositories for third-party backends and forbids plugin-specific core modifications.

### Correction to earlier working assumptions

The earlier proposal's API outline was substantially aligned with the current upstream design, but it was initially presented without verification. The interface is now confirmed directly from upstream source. The earlier broad statement that Hermes might not have a native Incus backend remains unverified as a current upstream fact; the inspected built-in backend table includes local, Docker, Modal, Daytona, Vercel Sandbox, SSH, and a device-specific route, while third-party providers are resolved through the plugin registry.

### Not yet established

- Incus container vs VM support scope.
- Local vs remote Incus daemon support.
- Whether the Incus client should use the API, CLI, or both.
- Instance identity, persistence, lifecycle and recovery semantics.
- Mount, credential, networking and security policy.
- Long-lived process and interactive stream implementation.
- Exact Docker parity requirements.
- Hermes compatibility floor.

### Next

Map the actual Docker implementation and Singularity plugin against the provider contract before writing Incus code.
