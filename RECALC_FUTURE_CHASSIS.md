# Recalculate next-year chassis (Save Lab button)

This is the formula the game uses when it recalculates a next-year chassis project. It comes from development_manager `_compute_projection` and `_apply_concept_modifiers` in build 5.

**Verification:** I checked it against all 10 AI projects in your S3 week 9 and week 14 saves.
- Retained potential, wind and catch-up all match exactly.
- After removing the formula's other parts, the leftover random value always fell inside ±3.
- Baseline targets match exactly.

There is a reference implementation in [recalc_future_chassis.py](/mnt/project-files/save-lab/recalc_future_chassis.py). It works on the loaded save JSON, so you can port it or call it as is.

## What the button changes

It only changes `teams.<Team>.development.projects.future`:
- `concept.projection`: the potentials and the info fields listed in step 6.
- `prototype.baseline`: only if the prototype stage has already produced one.

Mass, budget, phase and progress are left as they are.

**Random options:**
- **Re-roll:** a fresh `uniform(−3, 3)` for each of the 6 rolled stats (the 5 designer stats and tyre management). This is what the game does.
- **No random:** the random part is set to 0. This gives the expected value of the design.

## Inputs

| Input | Where in the save |
|---|---|
| Current car potential | `teams.<T>.chassis_profile.potential` |
| Era and severity | `regulations.technical_regulation_era`: if `announcement_sent` and `upcoming` are set, use `upcoming` / `upcoming_severity`, otherwise `current` / `current_severity`. A dropdown to override this is useful. |
| Era definition | `formula_regulation_governance.definition_snapshot.technical_regulation_era`: `severities[sev].retention` and `concept_strength`, plus `options[key].concept_attribute_multipliers` |
| Wind tunnel level | `teams.<T>.headquarters.wind_tunnel` |
| Philosophy, concept, focus | `projects.future.settings.design_philosophy`, `car_concept`, `car_focus` |
| Chief Designer skills | the `staff` entry with `role` = `chief_designer` and `contract.team` = T, under `skills`: `skill`, `slow_spd`, `med_spd`, `high_spd`, `straights` |
| Head of Dynamics tyre skill | the `staff` entry with `role` = `head_of_dynamics`, `skills.tire_mgmt` |
| Concept modifiers | the pack's car_concepts.json, `[concept].potential_modifiers`. Without the pack, take the stored `projection.car_concept_modifiers` and divide by the old era multiplier (step 4). |
| Constants | your pack's constants.py (values below) |

**Effective staff skill:** the skill is adjusted by morale.
`int(skill + (morale − 50) / 50 × 2.0 + 0.5)`, clamped to 1–20.
Morale = 50 + the sum of `morale_effects[].amount`, clamped to 0–100. The 2.0 is `STAFF_MORALE_SKILL_DELTA_AT_EXTREME`.

## Steps

The 11 keys are: `team_pace slow med high straight tyre_management chassis_reliability dirty_air_sensitivity acceleration braking aero_efficiency_rating`.
- `clamp` means 1–100 (`CHASSIS_DEV_RATING_MIN` / `MAX`).
- For `aero_efficiency_rating`, clamp to 0–100 (`AERO_EFFICIENCY_RATING_MIN` / `MAX`).

**1. Retained potential (all 11 keys)**
`R[k] = clamp(50 + (potential[k] − 50) × retention)`

**2. Designer stats** (`team_pace`, `slow`, `med`, `high`, `straight`)
`T[k] = clamp((0.75 × R[k] + CD_skill[k] + rnd) × wind × philosophy × catchup)`
- `wind` = 1 + 0.015 × wind tunnel level
- `philosophy` = cautious 0.975, balanced 1.0, aggressive 1.025, experimental 1.05
- `rnd` = `uniform(−3, 3)` for re-roll, or 0 for no random

**Tyre management**
`T = clamp((0.75 × R + HoD_tire_mgmt + rnd) × wind × philosophy)` (no catch-up)

**Other 5 keys**
`T[k] = R[k]`

**3. Catch-up** (calculated once per team)
- Team average = mean of `chassis_profile.potential` over `team_pace slow med high straight acceleration braking aero_efficiency_rating`.
- Grid average = mean of those team averages over every team in `teams` (inactive teams are stored separately, so they don't count).
- `gap% = (team − grid) / |grid| × 100`
- If `gap% ≥ 5`: `mult = 1 − (floor((gap% − 5) / 2) + 1) × 0.02`
- If `gap% ≤ −5`: `mult = 1 + (floor((|gap%| − 5) / 2) + 1) × 0.02`
- Otherwise `mult = 1.0`.
- Clamp to 0.90–1.10.

Your pack uses a step value of 0.02 (vanilla is 0.01).

**4. Car concept modifiers**
For each `potential_modifiers[k]` where k is one of the 11 keys:
`T[k] = clamp(T[k] + mod × eraMult)`
`eraMult = max(0, 1 + (f − 1) × concept_strength)`, where f = `concept_attribute_multipliers[concept][k]`, or 1.0 if it's missing.
`car_mass_kg` is only recorded, not added to T.

**5. Focus**
If `car_focus` is one of `slow med high straight tyre_management chassis_reliability`:
`T[focus] = clamp(T[focus] + 2.0)`

**6. Write the projection**
- `potential_current` = R
- `potential_targets` = T
- `potential_deltas[k]` = T − R
- `pace` = deltas for `slow med high straight`
- `team_pace_delta`, `tyre_wear`, `reliability`, `dirty_air`, `aero_efficiency_rating` = deltas for `team_pace`, `tyre_management`, `chassis_reliability`, `dirty_air_sensitivity`, `aero_efficiency_rating`
- `catchup_multiplier`, `team_avg_7` / `_8`, `grid_avg_7` / `_8`, `grid_gap_pct`
- `wind_level`, `wind_multiplier`, `design_philosophy_multiplier`
- `technical_regulation` (the era profile used)
- `car_concept_modifiers` (the values after eraMult)

`lap_time` is left stale. I believe it's only an estimate shown on screen, but that's inferred, not checked.

**7. Baseline** (only if `prototype.baseline` exists)
`baseline.targets[k] = clamp(T[k] × baseline.share × plan.baseline_multiplier) + chassis_baseline_edit_deltas[k]`
Also set `baseline.potential_targets` = T.

Keep the stored `share`. The game would recalculate it with the Technical Director's current skill, but the share has nothing to do with the era.

## Notes

- When the car is finished, the game reads `projection.potential_targets` and `prototype.baseline.targets` (`_finalize_project`). So whatever the button writes becomes next year's car.
- **Skill changes:** staff skill and morale change during the season. A recalculation now uses today's skills, so "no random" won't exactly match a projection the game made in week 2.
- **Government reset:** if one is announced for next season, the game uses retention 0.25 and doubles staff, facility and random. The reference code doesn't handle that case.
- **Era not announced yet:** the game designs with the current era until the announcement. Use the era override if you want next season's era applied early.
- **Concept phase:** the game also sets `concept.ready` to false when it recalculates a concept-phase project. The button doesn't need to.
