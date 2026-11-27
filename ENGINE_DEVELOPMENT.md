# Engine development: how next year's engine is calculated (build 5)

Source: `game_state._ensure_passive_engine_project` (works teams, lines 9278–9470) and `_ensure_passive_external_supplier_project` (suppliers, lines 9673–9870). Both use the same maths. Checked against `ToyotaSeason5Week16_Manual.json`, where every project stores its full breakdown in `engine_project.gains`.

## When it runs

- The project is created once, at the start of the season, and its target is fixed then. The random rolls are seeded by team and season, so reloading a save gives the same rolls.
- Each week: progress = elapsed weeks ÷ duration. The projected ratings move from current toward the target in step with progress (`_update_passive_engine_project_weekly`).
- At rollover the target becomes next year's engine. Edits made to `target_ratings` in a save carry through: confirmed with Bruno's Mugen Honda and Peugeot edits.

## Power, reliability and efficiency

gain = `GAIN_PER_SKILL` (0.25) × Head of Engine skill × focus mult × plant mult (+ random `ENGINE_DEV_RANDOM_MIN/MAX`, ±2)

- **Plant mult** = 1 + `ENGINE_DEV_PLANT_MULT_PER_LEVEL` (0.01) × plant level (0–10).
- **Power only** is also multiplied by a balance mult, before the random roll, that compares the engine with the grid average power:
  - within `ENGINE_DEV_POWER_BALANCE_THRESHOLD` (5) → ×1
  - ahead → `AHEAD_BASE_MULT` 0.75 − `BALANCE_STEP` 0.05 per point beyond the threshold
  - behind → `BEHIND_BASE_MULT` 1.25 + 0.05 per point
  - clamped to `GAIN_MULT_MIN/MAX` (0.25–2.0)
  - The unit (rating points) is inferred from how the save's values fit.
- **Focus mults** (hardcoded `ENGINE_DEV_FOCUS_MULTIPLIERS` in game_state.py, so a pack can't change them):

| Focus | Power | Reliability | Efficiency |
|---|---|---|---|
| Balanced | 1.0 | 1.0 | 1.0 |
| Power | 1.25 | 0.9 | 0.85 |
| Reliability | 0.85 | 1.35 | 0.8 |
| Efficiency | 0.85 | 0.8 | 1.35 |

The AI picks focus by a seeded random choice among the four (hardcoded). Partner guidance can set a supplier's focus.

Examples:
- Ferrari power: 0.25 × 19 × 1.03 = 4.89, × 0.65 (7.7 points ahead) = 3.18, then a −1.25 roll gives **+1.93**.
- Toyota power: 0.25 × 20 × 1.25 × 1.03 = 6.44, × 1.0, then +0.58 gives **+7.02**.

## Mass

1. Bracket factor = `BRACKET_FACTOR_BASE` (1.0) + `BRACKET_FACTOR_STEP` (0.01) × floor((`WEIGHT_MAX_KG` 200 − current mass) ÷ `BRACKET_SIZE_KG` 10). A lighter engine gets a **bigger** factor.
2. After staff = current × bracket factor − `WEIGHT_KG_PER_SKILL` (0.25) × weight skill.
3. After plant = × plant weight mult: a straight line from `AT_LEVEL_1` 0.99 to `AT_LEVEL_10` 0.90. Level 0 → ×1.0 (inferred).
4. Final = + random `WEIGHT_RANDOM_MIN/MAX_KG` (±5), clamped to 100–200 kg.

Ferrari: 118.8 × 1.08 − 4.25 = 124.1 → × 0.97 = 120.4 → −3.2 = **117.2 kg (−1.7)**.

With vanilla values most engines get heavier each year: on average Ferrari +1.5, Toyota +2.1, Mugen +5.0, Peugeot +4.5 kg.

Options for a downward drift, as average change per year:

| Change | Ferrari | Toyota | Mugen | Peugeot |
|---|---|---|---|---|
| BASE 0.98 | −0.8 | 0.0 | +2.7 | +1.9 |
| BASE 0.96 | −3.1 | −2.2 | +0.3 | −0.7 |
| BASE 0.95 | −4.3 | −3.2 | −0.8 | −2.0 |
| STEP 0.005, KG_PER_SKILL 0.1, plant 0.98/0.95, random −7/+3 | −2.2 | −1.9 | −0.9 | −1.6 |

- BASE, STEP and the random roll affect works teams and suppliers alike.
- Weight skill and plant level favour works teams, because suppliers have skill 8 and plant level 1–2.
- A smaller `BRACKET_SIZE_KG` makes engines *heavier*: more brackets mean a bigger factor.

## Duration

weeks = straight line from `WEEKS_AT_TIME_SKILL_1` (50) to `_20` (40) on the time skill. Ferrari's 17 gives 41.6 weeks; suppliers' 8 gives 46.3.

## External suppliers

- Head of Engine skills are all 8 (hardcoded).
- Plant level = 1 + floor(season budget ÷ `ENGINE_DEV_SUPPLIER_BUDGET_PER_PLANT_LEVEL_M`), clamped to 1–10. Bruno's value is 4.0, which gives Mugen, Ford and Renault level 2, and Peugeot and Lamborghini level 1.
- Season budget = annual_budget_m + this season's customer contract costs + partner funding.

## Pack vs hardcoded

- **Pack (constants.py, all overridable):** every `ENGINE_DEV_*` value named above.
- **Hardcoded:**
  - focus multipliers
  - AI focus choice
  - supplier skill 8
  - clamps (plant 0–10, supplier plant 1–10, skills 1–20)
  - seeding of the rolls
