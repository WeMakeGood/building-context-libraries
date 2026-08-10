# Skill 1.7.0 — Guardrails Versioning Integration

*Plan for review. Drafted 2026-06-16. Nothing in the skill is edited until this is approved.*

---

## Goal

Wire the skill into the `makegood-guardrails` versioned-dependency system (already live; the live `library/context-library` is a working consumer). Two jobs:

1. **New-library build** — libraries are born as consumers: scaffold `guardrails.lock`, resolve+vendor pinned F0/S0 from `makegood-guardrails` rather than copying skill-local files.
2. **Existing-library upgrade** — a new Phase-M migration converts pre-1.7 libraries (hand-owned F0/S0, no lock) into consumers, zero-behavior-change.

**Decisions already settled (this session):** seed source = resolve from `makegood-guardrails` (skill stops being a guardrails *content* source); upgrade path = Phase-M migration (not standalone). Per-module git tags. Pinned-by-default. Report-only `--check`.

**Version:** 1.6.0 → **1.7.0** (minor — new capability, new migration, new templates).

---

## Scope correction from the touchpoint audit

The "copy F0 verbatim" mental model is **not** spread across ~20 places as first feared. The audit (grep for `verbatim|copies it|copied from`) found it in exactly **4 lines**:

- `references/TEMPLATES.md:167–168` — the build-state table rows: `F0... complete (template — verbatim)`
- `references/ARCHITECTURE.md:139` — "every library copies it verbatim into Foundation"
- `references/ARCHITECTURE.md:586` — "copied from `templates/guardrails/` during Design"

The other ~16 F0/S0 references are about **always-load discipline** or the **worked example** — both of which survive unchanged. So the conceptual shift is small and localized; the bulk of the work is additive (new migration, template swap, lock scaffolding).

**Validation scripts need NO change.** `validate_library.py:217` and `count_tokens.py:79` reference F0/S0 by name only to enforce hard-rule Required-Reading placement. They don't assume the copy mechanism. Confirmed by audit.

---

## The model shift (old → new), stated once

- **Old:** F0/S0 are skill-local files (`templates/guardrails/`) copied verbatim into each library's `modules/` during Design/Build.
- **New:** F0/S0 are versioned modules owned by `makegood-guardrails`. A library declares versions in `guardrails.lock` and vendors them via `build-deploy-bundles.py --resolve-guardrails`. The vendored copy carries a GENERATED banner. The library build expands the vendored copy (offline); resolution is a separate network step at build/migration time only.

Every prose edit below is an instance of this one shift. The skill must not be left half-shifted (some passages saying "copy," some "resolve") — that contradiction is the failure to avoid.

---

## Change set

### A. Templates (mechanical, additive)

**A1.** Replace `templates/build-deploy-bundles.py` with the resolve/update/check version already written and validated in `library/context-library/scripts/`. (Adds `--resolve-guardrails`, `--update-guardrails KEY=VERSION`, report-only guardrail drift in `--check`. Requires PyYAML; default build still offline.)

**A2.** Add `templates/guardrails.lock` — a template lock with `source:` set to the makegood-guardrails URL, `declared:` at the skill's default versions (F0 1.3.0 / S0 1.0.0), and `resolved:` with `sha: null` placeholders + the `vendored:` paths (`modules/foundation/F0...`, `modules/shared/S0...`). PHASE_4 copies this in, then resolves.

**A3.** `templates/guardrails/` — **keep as worked-example reference, demote from seed.**
   - Fix the `module_id: F#` → `F0` typo in the F0 copy (the bug that would otherwise propagate; fixed here by editing the reference copy).
   - Update both files to match the current repo content (F0 1.3.0 with Gate 6, S0 1.0.0) so the worked example doesn't teach from stale content.
   - Add a header note to each: "Reference copy for the worked-example shape lesson and offline inspection. NOT the seed — libraries vendor F0/S0 from makegood-guardrails via guardrails.lock. Do not edit to change library behavior; edit upstream."
   - *Rationale:* ARCHITECTURE's "Shape Reference: F0 as a Worked Example" (line 137) and 3 other refs teach module-writing from this file. Deleting it breaks pedagogy. Keeping it as a labeled reference preserves teaching and kills the typo, without it being a seed that can drift into libraries.

### B. PHASE_4 (new-library build)

**B1.** New step in the deployment-scaffolding sequence (currently steps 1–5 around line 512), inserted before the build-script run:
   - Copy `templates/guardrails.lock` into `<OUTPUT_PATH>/guardrails.lock`.
   - Run `scripts/build-deploy-bundles.py --resolve-guardrails` to vendor pinned F0/S0 into `modules/`. Verify the resolved block gets real shas and the vendored files carry the banner.
   - **Network note:** this step requires reachability to makegood-guardrails. If offline, the build cannot seed guardrails — surface this rather than silently producing a library with no F0/S0.

**B2.** Wherever Design/Build currently says "copy F0/S0 from templates/guardrails into modules/" — replace with "F0/S0 are vendored by --resolve-guardrails from the pinned versions in guardrails.lock (Phase 4 deployment step). Do not hand-copy." (This is the model shift applied to PHASE_4. Exact lines to confirm during edit — the verbatim-copy framing in PHASE_4 is at line 206, but that's about HIGH-STAKES source content, NOT guardrails — leave it alone.)

**B3.** Update the final directory-tree illustration (line ~648) to show `guardrails.lock` at the library root.

**B4.** Update the Phase-4 self-check / GATE (lines ~582–613) to add: "guardrails.lock present and resolved (F0/S0 vendored with banner, resolved shas non-null)."

### C. PHASE_M (the upgrade migration) — new append-only entry

**C1.** Add to the Migration Index table (PHASE_M line ~40):
   `| 1.6.x | 1.7.0 | guardrails-versioning | Library has modules/foundation/F0_agent_behavioral_standards.md but no guardrails.lock at root |`

**C2.** New migration section `## Migration: guardrails-versioning (1.6.x → 1.7.0)`, matching the existing two migrations' shape (what/why/steps/log). Steps:
   - **Backup** (per the framework's standard pre-migration backup to `_pre_migration_backup/`).
   - **Interactive version-match:** determine which guardrails version the library's *current* F0 corresponds to, so adoption is zero-behavior-change. Compare the library's hand-owned F0 body against makegood-guardrails tags. If it matches a tagged version (e.g. content == f0-v1.2.0), pin that. If it matches nothing (hand-modified F0), surface to the user: pin to the closest version and show the diff Gate-by-Gate, or treat the local edits as deliberate and stop. **This is the judgment step that makes it an interactive migration.**
   - Install the lock (`templates/guardrails.lock`, adjusted to the matched version), copy the updated build script, run `--resolve-guardrails`, rebuild bundles.
   - Verify: vendored F0/S0 match the pinned version (banner present), bundles rebuilt, `--check` clean.
   - Log entry in process-log (per framework).
   - **Note:** after migration the user may *separately* choose to upgrade (e.g. to F0 1.3.0 for Gate 6) via `--update-guardrails` — that's adoption, distinct from the format migration. The migration itself is version-neutral: it converts to the consumer *system* at whatever version the library already effectively runs.

**C3.** Bootstrap signal (TEMPLATES.md "Session Bootstrap", line ~87 migration signals): add
   "- A `modules/foundation/F0_agent_behavioral_standards.md` present with NO `guardrails.lock` at the library root (pre-1.7 hand-owned guardrails — needs migration to the versioned-dependency system)."
   And update the migrate-prompt wording (line ~98) to mention the 1.7 migration when that signal is present.

### D. Prose model-shift (the 4 lines + supporting refs)

**D1.** `TEMPLATES.md:167–168` — change `(template — verbatim)` to `(vendored from makegood-guardrails @ locked version)`.

**D2.** `ARCHITECTURE.md:139` — "every library copies it verbatim into Foundation" → "every library vendors it into Foundation from makegood-guardrails at a pinned version (see 'Guardrails as a Versioned Dependency')." Keep the rest of the line (worked-example framing) intact.

**D3.** `ARCHITECTURE.md:586` — "copied from `templates/guardrails/` during Design" → "vendored from makegood-guardrails during the Phase-4 deployment step (pinned via guardrails.lock)."

**D4.** New short ARCHITECTURE subsection "Guardrails as a Versioned Dependency" — explains the lock, resolve/update/check, the offline-after-resolve property, and the network-at-build-time constraint. One place that owns the new model; other refs point to it.

### E. SKILL.md + CHANGELOG + release

**E1.** SKILL.md file-reference table (line ~76): update the build-deploy-bundles.py row to mention guardrail resolution. Add a guardrails.lock template row.

**E2.** SKILL.md: no change to the F0/S0 hard-rule passage (line 56) — always-load discipline is unchanged by versioning.

**E3.** CHANGELOG: new `## [1.7.0] — 2026-06-16` entry describing the capability, the migration, and the network-at-build-time constraint.

**E4.** Per repo CLAUDE.md release rules: bump version, commit, tag v1.7.0. (The aggregator update in makegood-skills / makegood-skills-internal is the separate Phase-D-collections step, done after.)

---

## Risks / open points

1. **Network at build time** — new hard dependency for builds *and* migrations. Documented in D4 + B1 + CHANGELOG. Accepted tradeoff (resolve is deliberate; resulting library is offline-capable).
2. **PyYAML dependency** — the template build script now imports yaml. Most environments have it; the script should fail with a clear message if absent. (Confirm the version I wrote does — it imports at top; consider a guarded import with an install hint.)
3. **Worked-example content drift** — keeping `templates/guardrails/` as a reference means it must be refreshed when F0/S0 change upstream, or the shape lesson teaches stale content. Mitigation: the header note says "reference, refresh from upstream"; it's not load-bearing for library behavior, only pedagogy, so drift here is low-stakes. Could later be auto-refreshed, out of scope for 1.7.0.
4. **Migration version-match ambiguity** — if a library's hand-owned F0 matches no tag (local edits), the migration must stop and ask, not guess. Spelled out in C2. This is the one genuinely interactive judgment in the migration.

---

## What this plan does NOT do

- Does not touch the makegood-skills / makegood-skills-internal aggregator collections (that's the post-1.7 propagation step — same existing skills.yaml tag-bump + sync flow).
- Does not change always-load classification, the hard-rule enforcement, or the validation scripts.
- Does not retro-migrate any existing client library (Phase E — per-client, on their schedule).
- Does not alter the offline bundle-build mechanism — only adds a resolve step upstream of it.
