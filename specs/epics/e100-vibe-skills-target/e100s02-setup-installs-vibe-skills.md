# e100s02: bigpowers setup installs Vibe skills to ~/.vibe/skills

<!-- story: e100s02 -->

Depends on e100s01 (rendered `.vibe/skills` must exist). Vibe discovers user-global
skills in `~/.vibe/skills/` (after project scopes, before `~/.agents/skills`), so
owning that path makes bigpowers the single channel for Vibe and shadows the stale
unmanaged copies in `~/.agents/skills` without deleting them.

## Requirements

### ADDED

- `distribution-targets.yaml` gains the host row `id: vibe, owner: install,
  path: .vibe/skills, mode: skill-links` — one owner, one path, per the e90 manifest
  rules; `scripts/validate-distribution-targets.sh` cross-checks that install.sh has
  `install_vibe`/`uninstall_vibe`.
- `install_vibe`/`uninstall_vibe` in `scripts/lib/install-targets-b.sh` (mimo pattern):
  link each rendered `.vibe/skills/<name>` into `~/.vibe/skills/<name>` and wire the
  `~/.vibe/AGENTS.md` context symlink; uninstall removes only managed symlinks.
- Three `case 'vibe':` blocks in `scripts/lib/install-helpers.js` (global install,
  project-local install, uninstall) mirroring the mimo cases.
- `{ id: 'vibe', name: 'Mistral Vibe', globalPath: '~/.vibe', localPath: '.vibe' }` in
  `scripts/lib/setup-catalogue.js` TOOLS, so `bigpowers setup` offers Vibe
  (SUPPORTED_IDS derives from it).
- A `Vibe` line in the `scripts/install.sh` header comment (supported-tools list).

## Out of scope

- hooks.toml guard ports, plugin packaging, MCP profile projection for Vibe.
- Project-scope `.vibe/skills` installs (trusted-folder semantics; user-global only).

## Acceptance

```bash
bash scripts/validate-distribution-targets.sh && bash scripts/install.sh --dry-run | grep -q vibe && grep -q "'vibe'" scripts/lib/setup-catalogue.js
```

## Verification Script

1. Validate the distribution manifest (one owner/path per host, installer cross-check).
2. Dry-run install.sh and confirm the vibe host appears with its links.
3. Confirm setup-catalogue exposes vibe in SUPPORTED_IDS.
