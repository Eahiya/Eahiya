# 🏎️ How v1 became Pitwall

> **Live app:** [f1-strategy-platform.vercel.app](https://f1-strategy-platform.vercel.app/) · **Source:** [Eahiya/f1-strategy-intelligence](https://github.com/Eahiya/f1-strategy-intelligence) · **Full method:** [METHODOLOGY.md](https://github.com/Eahiya/f1-strategy-intelligence/blob/main/docs/METHODOLOGY.md)
>
> Pitwall recommends Formula 1 pit strategies from real lap data. It started as a much simpler project. This page is the short story of what was wrong with the first version, and what each lesson changed.

---

## The question

A race is often decided in the pits. Every strategist keeps asking **"Do we pit now, or stay out?"** It's a trade-off between tyre wear, the time a stop costs in the pit lane, track position and luck: a safety car can make a stop far cheaper in an instant.

---

## v1: accurate models, wrong answers

The first version trained two Random Forests on **67,127 laps from 100 races I simulated myself**, then searched 1-, 2- and 3-stop plans for the fastest race.

On paper it looked good: R² 0.88 for lap times and 0.94 for tyre wear. In practice it recommended a **3-stop at Monza**, where real teams almost always stop once. Three lessons came out of that.

| Lesson from v1 | What changed in Pitwall |
|:--|:--|
| **The data was my own guess.** The models learned my simulator's tyre physics, which wore tyres harder than reality, and the optimiser exploited that error faithfully. | Real data: **103,123 laps from 92 races (2023–2026)** from OpenF1 and Jolpica, cleaned to 79,411 laps by removing pit laps, safety-car laps, wet running and traffic. |
| **A random split flatters you.** Laps from the same race sat in both train and test, so the scores were optimistic. | A **leave-one-race-out backtest**: each of 84 dry races is held out in turn, the whole model is refitted without it, and its predictions are compared with what happened. |
| **Validate the decision, not just the model.** A good R² said nothing about whether the strategy calls were right. | The backtest scores the calls themselves: stop counts against the top ten, first-stop laps, and 157 real undercuts. |

---

## Pitwall: how it works now

1. **Tyre model.** For each race, lap time = driver pace + compound offset + wear + fuel + warm-up, with a "cliff" where a tyre starts wearing faster. A **Bayesian hierarchical model (JAX + NumPyro)** pools races into curves for each circuit, so its 80% bands describe the *next* race there.
2. **Simulator.** A vectorised **Monte Carlo runs 2,000 races per plan**, with safety cars at each circuit's measured rate, measured pit losses, and plans that react to tyre wear and safety cars as a team would.
3. **Optimiser.** Enumerates every legal 1–3 stop plan, screens them in closed form, then simulates the best and refines their pit laps.
4. **App.** FastAPI serves the engine; a React + Vite app shows the plan, plays a simulated race on the real circuit outline, replays real races and reports every backtest metric.

---

## Results, on races the model never saw

| Check | Result |
|:--|:--|
| Real race times inside the simulated 80% range | **81.8%** of 533 drivers (target 75–85%) |
| Recommended stop count matches most of the top ten | **59%** of races (49 of 83) |
| Real undercuts called right | **60%** of 157, against 54% for "the car ahead keeps the place" |
| Per-lap tyre-wear error | **0.993 s**, against 1.018 s for a linear wear rate and 0.948 s for a LightGBM challenger |

**Still open:** the tyre model expects more wear than happens beyond about 20 laps into a stint, and 2026 cars have only one race per circuit so far. LightGBM is more accurate per lap, but it has no tyre curve the simulator could use. The project's README lists every known limitation.

---

▶ **[Open the live app](https://f1-strategy-platform.vercel.app/)** · 💻 **[Read the code](https://github.com/Eahiya/f1-strategy-intelligence)** · 📐 **[Full methodology](https://github.com/Eahiya/f1-strategy-intelligence/blob/main/docs/METHODOLOGY.md)**

Built by **[Eahiya A](https://github.com/Eahiya)** · [LinkedIn](https://linkedin.com/in/eahiya-azad-1428b6324) · [Portfolio](https://eahiya-portfolio.netlify.app/)
