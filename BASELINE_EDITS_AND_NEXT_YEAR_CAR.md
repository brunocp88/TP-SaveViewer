# Baseline edits and the next-year car (0.99.6 / build 9)

Findings from Bruno's 1996-pack Toyota career, S5W51 → S6W1 (checked 2026-11-22).

## 1. How a next-year chassis gets its numbers

For each stat:

```
baseline = potential × baseline_share × baseline_multiplier × baseline_build_share
           + team.chassis_baseline_edit_deltas[stat]
```

- **potential**: from the design projection. Its random roll is seeded from the design name, so it is deterministic.
- **baseline_share**: 0.70 + 0.0075×TD skill + 0.01×CFD×facility mult + philosophy offset. Under a government reset in 0.99.6 the base is 0.55 instead of 0.70, capped at 0.95. Values in this save run from 0.735 (Tyrrell) to 0.9625 (Ferrari).
- **baseline_multiplier** and **baseline_build_share** were 1.0 for every 2001 car in the S6W1 save.
- **aero_efficiency_rating** is the exception. It is rebased separately at rollover, so it does not follow the formula.
- The share is fixed at the end of the prototype stage. Only ratification, a government reset, or Spec B (now disabled in the 1996 pack) recalculates it.

Everything is stored in the design's `effect`: `potential`, `baseline_targets`, `baseline_share`, `baseline_multiplier`, `baseline_build_share`, `baseline_edit_keys` and `regulation_context`.

## 2. Baseline edit deltas persist every season

- The in-game **save editor** creates them: `SaveEditorScreen._set_live_car_value` and `_rebase_in_progress_chassis_projects`. Editing a live car stat stores the difference in the team's `chassis_baseline_edit_deltas`.
- The **game** applies them to every new chassis the team builds (`_prototype_baseline_projection`, `_build_chassis_design_effect`), not only to the car you edited. **An edit made once carries into every future car until the delta is removed.**
- `baseline_edit_keys` on a design just lists which stats were edited. It is harmless to leave in.
- The deltas are attached to the team key, so they carry over buyouts and rebrands. Benetton's deltas went straight to Renault (key "Benetton").

### Worked example: Lotus C2001-1 (share 0.865)

| stat | potential | × 0.865 | delta | stored baseline |
|---|---|---|---|---|
| team_pace | 55.33 | 47.86 | +6.01 | 53.87 |
| slow | 53.82 | 46.56 | +5.00 | 51.56 |
| med | 59.01 | 51.04 | 0 | 51.04 |
| high | 52.14 | 45.10 | +5.00 | 50.10 |
| straight | 55.26 | 47.80 | +7.01 | 54.81 |
| tyre_management | 58.53 | 50.63 | 0 | 50.63 |
| chassis_reliability | 39.73 | 34.36 | 0 | 34.36 |
| dirty_air_sensitivity | 47.02 | 40.67 | 0 | 40.67 |
| acceleration | 51.12 | 44.22 | +2.00 | 46.21 |
| braking | 52.37 | 45.30 | +2.00 | 47.29 |
| aero_efficiency_rating | 50.00 | 43.25 | 0 | 45.65 (rebased) |

### Renault example
Base pace 51.6 potential × 0.875 = 45.2. With the −5 delta the base pace was **40.2**.

## 3. Deltas in the original S6W1 save (rounded)

- Renault (Benetton): pace −5, slow −5, med −6, high −5, straight −5
- Williams: slow −1, high −1
- Ferrari: reliability −5
- McLaren: slow, med, high and straight +5 each
- Ligier: acceleration +4, braking +4, slow −2, med −2
- Jordan: acceleration +2, braking +2, tyre management +1
- Tyrrell: pace +5, med +5, acceleration +5, braking +5
- Minardi: pace +10.5, reliability +10, slow +3, med +5, high +5, braking +5, dirty air +4
- Lotus: pace +6, straight +7, acceleration +2, braking +2, slow +5, high +5
- None for Sauber, Arrows, Toyota or any inactive team.

## 4. Bruno's edited S6W1 save (`ToyotaSeason6Week1_Manual_edited.json`)

- **Renault:** pace, slow, high and straight are cleared, and the current car is restored (base pace 45.17, slow 55.93, high 46.55, straight 51.30). **Med still has −1** (delta −0.997; current 55.06 against 56.06 unedited).
- **Williams:** slow cleared, high −1 kept, **med +1 added**.
- **Minardi:** pace +10.5 → +0.5, everything else unchanged.
- **Lotus:** all cleared.
- Editing back through the editor leaves residues of a few thousandths (±0.007). They don't matter.
- **To remove an edit for good, delete the key from `chassis_baseline_edit_deltas`** (or set it to 0). Changing the car alone won't do it.

## 5. Regulation context and the rollover rebuild (0.99.6)

- At rollover and at regulation announcements, `DevelopmentManager._reapply_completed_future_designs` rebuilds any finished next-year design whose `effect.regulation_context` differs from the current context. Those announcements are the era announcement in week 41, the government reset announcement in week 1, and `schedule_roll`.
- Cars finished under 0.99.5 had no context, so 9 AI 2001 cars were rebuilt on the first 0.99.6 rollover.
- Fixed by adding this to each C2001-1 effect in the W51 save (`tp-saves/keep-2001-cars-S5W51/`), confirmed by Bruno's S6W1 save:
  `{"version":2,"season":6,"technical":{"key":"balanced","retention":1,"concept_strength":0.5,"concept_attribute_multipliers":{}},"government_reset":true}`
- A rebuild re-adds the team's baseline deltas, which is why the edits showed up on the rebuilt cars.
