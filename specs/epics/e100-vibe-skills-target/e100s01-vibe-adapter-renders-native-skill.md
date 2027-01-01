# e100s01: Vibe adapter renders Vibe-native SKILL.md and the registry row activates it

<!-- story: e100s01 -->

scripts/adapters/vibe.sh is a context-only stub (e37s13): it wires the AGENTS.md
symlink but renders no skills, and the targets.yaml vibe row carries `skill: null`,
so sync-skills.sh never renders for Vibe.

## Requirements

### MODIFIED

- **Before:** the targets.yaml vibe row has `skill: null` — no skills render for Vibe;
  `scripts/adapters/vibe.sh` only defines `wire_context`. **After:** the row names the
  `vibe` adapter with output `.vibe/skills`, and the adapter renders every skill as a
  Vibe-native `SKILL.md` (frontmatter `name` + `description`, body unchanged).

### ADDED

- The `vibe_skills_nonempty` contract in targets.yaml, enforced by a real assertion in
  `scripts/lib/target-contracts.sh` (a declared contract with no assertion fails).
- `scripts/test-vibe-adapter.sh` asserting the Vibe frontmatter shape: `name` matches
  `^[a-z0-9]+(-[a-z0-9]+)*$`, `description` is present, and no `model` key is emitted
  (the Vibe skill schema has no model field; unknown keys are ignored by Vibe but we
  render clean). Verified against the Vibe skill-creator schema (name regex, 1–64
  chars; description required, 1–1024 chars).

## Out of scope

- Vibe plugins (plugin.json + ai.mistral.vibe extension), hooks.toml ports of the guard
  scripts, knowledge and agent contributions — follow-up epic.
- Cleaning the stale unmanaged skill copies in `~/.agents/skills` (owner decision;
  destructive). `~/.vibe/skills` shadows them by Vibe's discovery order.

## Acceptance

```bash
bash scripts/test-vibe-adapter.sh && bash scripts/sync-skills.sh && test -f .vibe/skills/plan-work/SKILL.md && bash scripts/test-adapters.sh && bash scripts/test-adapter-render.sh && bash scripts/test-target-contracts.sh
```

## Verification Script

1. Render one skill through the vibe adapter and inspect the emitted frontmatter.
2. Run sync-skills.sh and confirm `.vibe/skills/<name>/SKILL.md` exists for all 80 skills.
3. Run the registry-driven adapter suites and the target-contracts suite.
