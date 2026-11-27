# What decides 1, 2 or 3 stops with refuelling (FPC 180, tank 160 kg, refuel 0.8 s per 10 kg)

Combined Track Pack 2 schedule tracks, Stint Lab lap solver. Pit loss = pit lane loss + 3.82 s average tyre service. Weight cost = lap time lost per 10 kg of fuel (layout). Fuel saved by a 2nd stop: carrying on average race fuel/12 less over the race, so gain = weight cost x laps x race fuel / 120. Margin = gain - pit loss: below 0 the 1-stop is better, well above 0 a 2-stop, very high pushes towards 3 stops.

## Summary

1. Fuel per race is normalized in Track Pack 2 (~260 kg, Monaco 222), so with a 160 kg tank every track needs at least 1 stop, and a 2nd stop always saves about 22 kg carried on average.
2. Race length in minutes decides most: fuel weight costs time on every lap, so a 104-minute race (Hungaroring) pays about 30% more for the same fuel than a 79-minute one (Hockenheim). Race length runs ~77 to ~110 minutes; the pack does not normalize it.
3. Layout adds about ±12%: weight slows acceleration (strongest) and corner speed, not braking. Slow, stop-start tracks (Hungaroring 0.28%, Monaco 0.27% of lap time per 10 kg) pay more than flat-out ones (Monza, Hockenheim 0.22%).
4. Pit loss (pit lane + ~3.8 s service) is the price of each extra stop. Refuel time hardly matters, since the total fuel added is about the same whatever the number of stops.
5. Result: Monza and Hockenheim 1-stop, Spa and Melbourne borderline, most tracks 2-stop, Montreal, Buenos Aires and Hungaroring leaning to 3.
6. In Bruno's uploaded tyremodel the soft, not fuel, creates the 3-stops (H-S-S-S, S-S-S-S). With almost no hard wear the result is fuel-only: H-H-H 11, H-H 5.

| Track | Laps | Race fuel (kg) | Weight cost (s/lap per 10 kg) | Pit loss (s) | Gain of 2nd stop (s) | Margin (s) | Fastest, hard ~no wear | Fastest, Bruno's file |
|---|---|---|---|---|---|---|---|---|
| Monza 2000s-20s | 53 | 261 | 0.19 | 26.8 | 22.0 | -4.8 | H-H | H-H |
| Hockenheim 2000s | 45 | 262 | 0.24 | 26.8 | 23.2 | -3.6 | H-H | H-H |
| Spa-Francorchamps 2000s | 44 | 261 | 0.25 | 23.1 | 24.2 | +1.1 | H-H | H-H-H |
| Melbourne 2000s | 58 | 263 | 0.23 | 26.8 | 29.2 | +2.4 | H-H | H-H-H |
| Monaco 2000s-20s | 78 | 222 | 0.21 | 26.8 | 30.6 | +3.8 | H-H-H (H-H +0.7) | H-S-S |
| Suzuka 2000s | 53 | 265 | 0.24 | 23.9 | 27.7 | +3.8 | H-H | H-H-H |
| Magny-Cours 2000s | 72 | 262 | 0.18 | 23.8 | 28.1 | +4.3 | H-H-H | H-H-H |
| Silverstone 2000s | 60 | 264 | 0.22 | 24.4 | 28.8 | +4.4 | H-H-H (H-H +0.1) | H-H-H |
| Imola 2000s | 62 | 263 | 0.22 | 24.4 | 29.6 | +5.2 | H-H-H | H-H-H |
| Catalunya 2000s | 65 | 262 | 0.21 | 23.8 | 29.5 | +5.7 | H-H-H | H-H-H |
| Interlagos 90s-2020s | 71 | 261 | 0.18 | 22.5 | 28.6 | +6.1 | H-H-H | H-H-H |
| Nurburgring 2000s | 67 | 260 | 0.20 | 22.8 | 29.3 | +6.5 | H-H-H | H-H-H |
| Estoril 80s-90s | 71 | 263 | 0.19 | 20.7 | 29.7 | +9.0 | H-H-H | H-H-H |
| Montreal 2000s | 70 | 260 | 0.20 | 19.8 | 30.5 | +10.7 | H-H-H | S-S-S-S |
| Buenos Aires 90s | 72 | 262 | 0.23 | 25.0 | 36.3 | +11.3 | H-H-H | H-S-S-S |
| Hungaroring 2000s | 70 | 262 | 0.25 | 21.9 | 38.4 | +16.5 | H-H-H | H-S-S-S |
