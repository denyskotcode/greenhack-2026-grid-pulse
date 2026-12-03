# Grid Pulse: ČEPS prize at GreenHack 2026

![Our team with the ČEPS prize at GreenHack 2026](images/greenhack_ceps_prize.jpg)

> 🏆 **We won the ČEPS prize** at GreenHack 2026 with Grid Pulse, our solution to the ČEPS *Grid Pulse Challenge*.

**Event:** GreenHack 2026, a 24-hour hackathon, 5–6 June 2026
**Challenge partner:** ČEPS, a.s., the Czech electricity Transmission System Operator
**Team:** Denys Kot, Mark Sylaiev, Elena Surovtseva
This repository is a short summary of the project. The full code is in a private team repository.

---

## The challenge

ČEPS runs the Czech high-voltage grid. Production must equal consumption at every moment, and more and more renewables, fewer conventional plants and wider electrification make that harder.

ČEPS asked for an **AI-powered, map-based view of the power grid** that helps operators make real-time decisions:

- a visual map of substations and lines that shows how load, generation and flows change over time;
- a chatbot that answers operators' questions in plain language ("What is happening at substation X?", "What can I do about it?");
- early warnings before a line overloads, and what-if checks such as "what happens if the line between two regions fails?"

The data was a synthetic grid with three sub-regions, based on the IEEE 118-bus network: about 7,000 hourly snapshots of load, generation, voltages and line flows.

---

## What we built

**Grid Pulse** is an interactive map of the grid that you can talk to, with a what-if simulator that re-solves the grid live.

- **Live grid map:** 118 buses and 186 lines and transformers on a deck.gl map. Line loading, bus voltages, regional balance, cross-region tie flows and generation mix change hour by hour. Four ready scenarios: calm day, high wind, demand peak, line trip.
- **Simulation Mode:** a split screen with the **real** grid on one side and the **simulated** grid on the other. The operator stacks interventions (reconnect a line, trip a line, island a region, move or scale load and generation), and the backend re-solves a real **AC power flow** with pandapower. Both sides share one camera and one timeline, so the difference is visible at once.
- **Chatbot:** an LLM assistant with tool calling. It reads the same grid state as the map and answers operators' questions in plain language.
- **Forecasts and risk alerts:** 894 small ridge models predict regional demand, line loading and bus voltage 1–3 hours ahead. On held-out data the 1-hour demand forecast has 3.1% error, against 4.6% for persistence and 9.9% for the day-ahead forecast. The results show on the map as congestion and voltage risk overlays.

**Stack:** React, TypeScript, deck.gl, Zustand · FastAPI, pandapower · scikit-learn · Docker Compose, nginx · GitHub Actions

---

## Key decisions

1. **One shared data contract.** Every part (map, simulator, chatbot, ML models) reads the same `GridState` object, one per hour. That let three people build in parallel for 24 hours and connect everything at the end with no glue code.
2. **A real power flow, not an animation.** In what-if mode, a picture that only looks plausible is not good enough for a grid operator. We ran a real AC power flow on every edit, so the simulation follows physics, not a guess.
3. **Works even when the backend is down.** If the backend is not reachable, an estimator in the browser re-routes the flows itself, and the screen marks the result as an estimate. The demo never shows an empty screen.
4. **Simple, explainable models.** Ridge models per line and per bus train in milliseconds, can be read coefficient by coefficient, and beat persistence at every horizon. That matters more to an operator than a black box.
5. **Map and chat side by side.** The operator sees the grid and asks about it in the same view. ČEPS named this as the top priority.

---

## My part (Denys Kot)

- Built the first full version of the dashboard: the deck.gl map, timeline, alerts, legend and region balance panels.
- Designed and built **Simulation Mode**: the split-screen what-if view, the intervention panel and the FastAPI backend that re-solves the grid with pandapower.
- Worked on the data pipeline that turns the raw dataset into hourly grid states, and on the shared data contract.
- Packaged the app with Docker Compose (FastAPI backend plus an nginx-served frontend) and wrote the project documentation.
