# CLAUDE.md

This repo hosts agent skills for gathering requirements. When editing them:

- Read [`CONTEXT.md`](./CONTEXT.md) and use its vocabulary — *the ground*, *grounded question*, *flavor*, *the batch*, *fog of war*, *destination*, *living doc*.
- Keep the skills **predictable**: the same process every run. Prefer sharpening a leading word or a completion criterion over adding prose.
- `gather` and `to-requirements` share one spine; the three flavors (feature / bug / improvement) are branches of it, not separate skills. Keep them merged.
- Both skills are **user-invoked** (`disable-model-invocation: true`) — the `description` is human-facing, with no trigger phrasing.
- `gather` discloses its living-doc format to `skills/gather/REQUIREMENTS-FORMAT.md`; keep that pointer intact when reorganizing.
