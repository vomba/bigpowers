# e100s03: verify-install covers vibe, rendered output is ignored, docs and dogfood

<!-- story: e100s03 -->

Depends on e100s02. Closes the epic: the host is covered by the install verifier, the
rendered output stays out of git, the epic is registered in the planning SoT, and the
integration is dogfooded into the owner's actual Vibe.

## Requirements

### ADDED

- Vibe checks in `scripts/verify-install.sh` mirroring the mimo block:
  `install_vibe()`/`uninstall_vibe()` present, `VIBE_SKILLS_DIR=` targets
  `~/.vibe/skills`, `setup_supports vibe`, and a `case 'vibe'` in install-helpers.js.
- `.vibe/skills/` in `.gitignore` (rendered output is a local artifact, like
  `.mimocode/` and `.zcode/`; the repo root has no hand-maintained `.vibe/` config).
- Epic registration: `specs/release-plan.yaml` epics list entry (status in_progress),
  `specs/execution-status.yaml` seeded via `scripts/sync-status-from-epics.sh`, and
  `specs/state.yaml` active_epic/handoff/decisions updates.
- Dogfood: the rendered skills linked into `~/.vibe/skills/` so the owner's Vibe loads
  the current catalog (shadowing the stale `~/.agents/skills` copies by discovery
  order).

## Out of scope

- Deleting the stale `~/.agents/skills` copies (owner decision; destructive).
- A native Vibe plugin or hooks — follow-up epic.

## Acceptance

```bash
bash scripts/verify-install.sh && git check-ignore .vibe/skills && test "$(ls ~/.vibe/skills | wc -l | tr -d ' ')" -ge 80
```

## Verification Script

1. Run the full install verifier; the vibe block must pass.
2. Confirm git ignores the rendered output directory.
3. Confirm ~/.vibe/skills holds the full catalog (80 skills) with Vibe-native frontmatter.
