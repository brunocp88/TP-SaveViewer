# DNF and reliability rolls (build 5, TeamPrincipal 5.exe)

Traced from bytecode (managers/race_manager.py `_update_sim_step` ~12125–12320, engine_manager.py, parts_inventory_manager.py, car_ratings.py). Not verified in-game. Every roll below is an independent random check, made each lap for each running car.

## 1. Generic "mechanical failure" (the regulation roll)

chance per lap = `mechanical_dnf_prob_per_lap` × chassis factor × parts factor × technology factor × track factor

- **Base:** the current `reliability_profile` regulation option (state.regulation_reliability_prob, passed to both live and simulated races as `mechanical_override`). The fallback is 0.0012 if the option lacks the field. The config.json incidents value is used only if no regulation value exists.
  - 1992/1986 mods: bulletproof 0.0006, high 0.0012, good 0.002, meddling 0.003, bad 0.0045 (default).
- **Chassis factor:** from `chassis_reliability` rating, linear between rating 1 → ×8, 25 → ×4, 50 → ×1, 75 → ×0.6, 100 → ×0.1 (`rating_to_reliability`).
- **Parts factor:** product over car_parts.json parts of (1 + `max_mechanical_dnf_increase` × (1 − condition/100)). With the mod values (0.003–0.008) a fully worn car is only ×1.028. The game multiplies by these values; it does not add them to the per-lap chance.
- **Technology factor:** fitted technologies' `mechanical_failure_multiplier`.
- **Track factor:** `track_dnf_mult`. It also scales **crash and collision** chances.
- Weather and safety cars don't change this roll. Engine reliability is not part of it.

Example: 0.003 base, chassis 50, new parts → 0.3%/lap → about 16.5% over 60 laps. Chassis 25 gives about 52%; chassis 75 gives about 10%.

## 2. "Engine failure" (three separate rolls, none use the regulation)

- **High engine mode:** 0.001/lap at any condition. Low and medium modes: 0.
- **Low reliability rating:** if the engine `reliability_rating` is ≤35, 0.0005 + 0.0005 × (35 − rating)/34 per lap (0.05%–0.1%), at any condition. Above 35: 0.
- **Wear:** below 50 condition, `fail_prob_per_lap_over_50_wear` per lap (default 0.01 = 1%).

**Engine reliability mainly works through wear.** Wear/lap = `base_wear_per_lap` (default 0.18) × reliability multiplier × mode (high ×1.25).

- Reliability multiplier for rating ≥50: 1 − 0.6 × (rating − 50)/50, so 50 → ×1.0, 75 → ×0.7, 100 → ×0.4.
- Reliability multiplier for rating <50: 1 + 1.5 × (50 − rating)/50, so 25 → ×1.75, 1 → about ×2.5.
- Laps from 100 down to 50 condition with the defaults: rating 100 about 690, rating 50 about 280, rating 25 about 160.
- Power loss is also tied to condition.

## 3. Supplier parts (gearbox, brakes, ECU, suspension)

These only fail below 50 condition. Each part then rolls its own `fail_prob_over_50` per lap, and the retirement is named "<part> failure".

## 4. Car parts (front wing etc., car_parts.json)

These have no failure roll of their own. They only feed the parts factor in roll 1. Front wing contact damage is separate and is not a reliability roll.

## 5. ERS

ERS has its own per-driver failure chance (`_evaluate_ers_failure_for_lap`), which was not traced.

## Lap count

All rolls are per lap, not per km, so more laps means more risk. For example, at 0.003: 50 laps about 14%, 60 laps about 16.5%, 78 laps about 21%.

To equalise per-race risk, set `track_dnf_mult` ≈ reference laps / track laps (Monaco 78 → 60/78 = 0.77). This also lowers crash and collision chances, and it doesn't affect the engine or wear rolls.
