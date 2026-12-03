# 🏎️ How My F1 Pit Strategy Predictor Works

> **Live platform:** [f1-strategy-platform.vercel.app](https://f1-strategy-platform.vercel.app/) · **Source:** [Eahiya/f1-strategy-intelligence](https://github.com/Eahiya/f1-strategy-intelligence) · **Built with:** React, FastAPI, scikit-learn, PyTorch, FastF1
>
> A deep dive into the problem, the system design, the numbers, and what's still wrong with it.

---

## 1. The problem

A Formula 1 race is often decided in the pits, not on the straights. Every strategist has to answer one question again and again: **"Do we pit now, or stay out?"**

It's a trade-off between several things pulling in different directions:

| Factor | Why it matters |
|:--|:--|
| **Tyre wear** | Worn tyres get slower every lap, and not linearly. |
| **Pit-stop time loss** | Every stop costs 18–26 s in the pit lane, depending on the circuit. |
| **Track position** | Coming out behind slower cars can undo the gain from fresh tyres. |
| **Race events** | A safety car makes a stop roughly 70% cheaper and can flip the best strategy. |

I wanted a system that makes that call from data: predict how fast each lap will be on each tyre, then search the strategy space for the fastest race.

---

## 2. The system

```mermaid
flowchart LR
    A[🏁 Race setup<br/>circuit, compound, weather] --> B[⚛️ React Dashboard]
    B -->|REST + WebSocket| C[⚡ FastAPI Backend]
    C --> D[🧠 Lap-time model<br/>Random Forest]
    C --> E[🛞 Tyre-degradation model<br/>Random Forest]
    C -.->|when available| F[📡 FastF1 / OpenF1<br/>real race data]
    D --> G[🔍 Strategy search<br/>1 / 2 / 3-stop]
    E --> G
    F -.-> G
    G --> H[📊 Best pit laps, compounds,<br/>time comparison + explanation]
    H --> B
```

- **Frontend (React + Recharts + Tailwind):** set up the race, see the lap-time and tyre curves, and compare strategies side by side.
- **Backend (FastAPI):** trains the models at startup and serves `/simulate`, multi-car, weather and live-race endpoints, plus a WebSocket for lap-by-lap updates.
- **Real-data layer:** a FastF1 client (with caching and timeouts) and an OpenF1 service pull historical sessions to enrich a simulation when they're reachable. If they're not, the system falls back to the models alone instead of failing.
- **Deployment:** frontend on Vercel, backend containerised with Docker.

---

## 3. The data

The models train on a dataset of **67,127 laps from 100 simulated races across 28 circuits**, produced by a race generator I wrote (`data_generator.py`). I went synthetic first because real lap data is messy and incomplete. The generator let me control every variable and know the ground truth.

The generator isn't random noise. Each lap is built from:

- **Circuit profile:** lap count, base lap time, pit-lane loss and a tyre-wear factor for each of the 28 circuits.
- **Tyre physics:** degradation grows as `rate × tyre_age^1.5`, scaled by compound, track temperature and weather.
- **Fuel burn:** cars get lighter, and faster, as the race goes on.
- **Drivers:** 8–15 per race, each with their own pace and tyre-management skill.
- **Events:** dry, light-rain and heavy-rain races, and a 30% chance of a safety car lasting 3–8 laps.

The cleaning pipeline (`data_pipeline.py`) drops incomplete rows, trims lap-time outliers outside the 1st–99th percentile per circuit, label-encodes circuits and compounds, and engineers features.

---

## 4. The features

| Lap-time model (9 features) | Tyre-degradation model (5 features) |
|:--|:--|
| circuit, compound, lap number, tyre age, tyre age², fuel load, fuel effect, stint progress, total laps | circuit, compound, tyre age, tyre age², stint progress |

`tyre_age²` is there because wear is non-linear. A Random Forest can learn curves, but giving it the shape directly helps it learn faster and generalise better.

---

## 5. The models and the search

**Two Random Forest regressors** (scikit-learn):

- **Lap-time predictor:** 150 trees, max depth 15. Predicts the lap time in seconds.
- **Tyre-degradation predictor:** 100 trees. Predicts how much pace the tyre has lost.

I picked Random Forests because the data is tabular, the relationships are non-linear, and I wanted feature importances I could show in the UI. There's also an experimental **PyTorch LSTM** (2 layers, 64 hidden units) that treats laps as a sequence.

**Strategy search:** for each circuit the optimiser builds every sensible 1-stop, 2-stop and 3-stop pit window (for example, a 1-stop between 25% and 65% race distance in 3-lap steps), tries the allowed compound combinations, and simulates the whole race lap by lap with the models. It adds the circuit's pit loss, and cuts it by 70% under a safety car. The fastest total race time wins, and the API returns a plain-English explanation of why.

---

## 6. Results

Measured on a random 80/20 train/test split of the simulated laps (`random_state=42`):

| Metric | Value |
|:--|:--|
| Lap-time model R² | **0.88** |
| Lap-time model MAE | **2.57 s** (≈ 2.9% of an average 87 s lap) |
| Tyre-degradation model R² | **0.94** |
| Full strategy search (1/2/3-stop, all windows) | **median ~8 ms** on 5 circuits, worst ~35 ms (Monaco, 78 laps) |

**What those numbers do and don't mean.** They show the models learned the simulator's physics well. They don't yet show the system beats a real F1 strategist, for the two reasons below.

---

## 7. What I learned, and what's still wrong

- **Accurate models ≠ good strategy.** With R² 0.88 the system still recommends a **3-stop at Monza**, where real teams almost always 1-stop. My simulated tyre wear is harsher than reality, and the optimiser faithfully exploits that error. The lesson: validate the *decision*, not only the model.
- **A random split flatters you.** Laps from the same race land in both train and test, so the scores are optimistic. The honest version holds out whole races, and ideally whole circuits.
- **Graceful degradation matters in production.** FastF1 calls can hang for a long time. Wrapping them in timeouts, caching and a synthetic fallback was the difference between a demo that works and one that spins forever.

**Next:**

1. Calibrate tyre wear against real FastF1 stint data from 2022–2024, then re-check Monza, Monaco and Hungary against what teams actually did.
2. Switch to a race-level (grouped) train/test split and report those metrics.
3. Validate recommendations against real race outcomes and publish the hit rate.

---

## 8. Try it

▶ **[Open the live platform](https://f1-strategy-platform.vercel.app/)** · 💻 **[Read the code](https://github.com/Eahiya/f1-strategy-intelligence)**

Built by **[Eahiya A](https://github.com/Eahiya)** · [LinkedIn](https://linkedin.com/in/eahiya-azad-1428b6324) · [Portfolio](https://eahiya-portfolio.netlify.app/)
