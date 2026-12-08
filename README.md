# Hermes Incus

An external terminal-environment backend plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent), using [Incus](https://linuxcontainers.org/incus/) to provide isolated execution environments.

The intended outcome is to make Incus a first-class alternative to Hermes' Docker-backed execution path while preserving Hermes' native terminal, file, code-execution, process, and lifecycle behaviour wherever the upstream plugin contract permits.

## Project status

This repository is at the investigation stage. The upstream Hermes terminal-environment provider interface has been confirmed, but no Incus implementation or Incus-to-Hermes capability mapping has yet been committed.

Start with:
- [Project state](PROJECT-STATE.md) — scope, verified facts, assumptions, and unresolved decisions.
- [Progress](PROGRESS.md) — chronological investigation and implementation trace.

## Design constraint

Do not equate an Incus instance with a Docker container by name alone. Establish the operational contracts first: identity, lifecycle, persistence, filesystem visibility, command execution, background processes, resource limits, networking, security boundaries, and optional interactive streams. Containers and virtual machines may require distinct implementation paths.

The plugin should remain outside Hermes core unless investigation demonstrates that a generic upstream extension seam is missing. Any such gap should be documented as a generic capability request, not patched with Incus-specific core logic.
