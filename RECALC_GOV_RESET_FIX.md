# Save Lab v0.63: next-year chassis recalc ignores the government reset

## Symptom (ToyotaSeason5Week28_Manual, Tyrrell)

The 2001 government reset is announced (`government_reset_state.announced_for_season` = 6). Recalculating with the same era, kept rolls, philosophy, concept and focus still changes these stats:

| Stat | Tyrrell potential now | Game (gov reset, ×0.25) | Save Lab (era Balanced, ×0.92) |
|---|---|---|---|
| Reliability | 51.74 | 50.44 | 51.60 (+1.16) |
| Dirty air | 53.76 | 50.94 | 53.46 (+2.52) |
| Acceleration | 50.64 | 50.16 | 50.59 (+0.43) |
| Aero efficiency | 49.36 | 49.84 | 49.41 (−0.43, not shown in the dialog) |
| Braking | 50.00 | 50.00 | 50.00 |

The five designer stats and tyre management come back unchanged. Their kept roll is back-calculated with the same (wrong) formula, so the error cancels out. The five stats that are simply R have no roll to absorb it.

## Cause

`recalcFutureChassis` always uses the era's retention. The game (`development_manager._compute_projection`, lines 2733–2797, build 5) uses the government-reset profile for every key in its `affected_keys`:

- **R:** retention = `gov.retention` (0.25) instead of the era's.
- **Designer stats and tyre:** CD/HoD skill × `staff_mult`, random range × `random_mult`, and wind = 1 + (wind − 1) × `facility_mult`.
- Concept modifiers (with the era's concept multiplier), catch-up and the +2 focus are unchanged.
- The projection stores `wind_multiplier` **without** the facility mult (Tyrrell 1.045 at tunnel level 3; the game actually used 1.09).

The profile is stored on the projection as `concept.projection.government_reset` (`active`, `retention`, `staff_mult`, `facility_mult`, `random_mult`, `affected_keys`), so the Save Lab doesn't need constants.py for it.

## Fix (in `recalcFutureChassis`)

```js
// near the top, after `era` and `pot`:
const gov = (p.government_reset && p.government_reset.active) ? p.government_reset : null;
const govKey = k => !!gov && (!Array.isArray(gov.affected_keys) || gov.affected_keys.includes(k));
const gm = (f, d) => Number.isFinite(Number(gov?.[f])) ? Number(gov[f]) : d;

// R:
const R = {};
for (const k of RECALC_KEYS) {
  const keepK = govKey(k) ? gm('retention', 0.25) : keep;
  R[k] = recalcClamp(k, 50 + (recalcClamp(k, Number(pot[k] ?? 50)) - 50) * keepK);
}

// per-stat staff / roll / wind (designer stats and tyre):
const sMult  = k => govKey(k) ? gm('staff_mult', 1) : 1;
const rMult  = k => govKey(k) ? gm('random_mult', 1) : 1;
const windK  = k => govKey(k) ? 1 + (wind - 1) * gm('facility_mult', 1) : wind;

for (const k of RECALC_DESIGNER)
  T[k] = recalcClamp(k, (R[k] * RECALC_C.CARRYOVER
          + recalcStaffSkill(raw, team, 'chief_designer', RECALC_CD_SKILL[k]) * sMult(k)
          + roll(k) * rMult(k)) * windK(k) * phil * cu.mult);
T.tyre_management = recalcClamp('tyre_management', (R.tyre_management * RECALC_C.CARRYOVER
          + recalcStaffSkill(raw, team, 'head_of_dynamics', 'tire_mgmt') * sMult('tyre_management')
          + roll('tyre_management') * rMult('tyre_management')) * windK('tyre_management') * phil);
```

Keep rolls: in the back-calculation, divide by `windK(k)` instead of the stored `wind_multiplier`, and by `rMult(k)` as well, so `kept` is the raw ±3 roll. Re-roll then gives ±3 × random_mult, as the game does.

Keep storing `wind_multiplier` = plain wind and leave `government_reset` on the projection untouched, matching the game.

If a reset is announced but a project has no stored `government_reset` (for example, one started after the announcement), the game still applies it. In that case, build the profile from `government_reset_state.announced_for_season === season_no + 1` and the pack's `GOV_RESET_*` constants.

Baseline share: under a reset, the TD and CFD parts of the share are also × the mults (Tyrrell `cfd_share` 0.06 = 3 × 0.01 × 2). The Save Lab only shifts the philosophy offset, so it is already fine.
