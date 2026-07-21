# priority-inversion-simulator
Priority Inversion Simulator is an interactive web application that demonstrates Operating Systems concepts of priority inversion and priority inheritance using the Mars Pathfinder case study . It visualizes thread scheduling, mutex locking, CPU allocation and event timelines through animations to make complex scheduling behavior easy to understand

# Priority Inversion Simulator — Mars Pathfinder Case Study

An interactive Operating Systems course project that visually demonstrates
Priority Inversion and how Priority Inheritance solves it, using the
classic Mars Pathfinder (1997) bug as a case study.

## Tech stack
- React 19 + Vite
- Tailwind CSS v4
- Framer Motion (animations)
- React Icons
- React Router (HashRouter — no backend needed)
- html2canvas + jsPDF (bonus: screenshot & PDF export)

No backend, no database — everything runs entirely in the browser.

## Getting started

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173).

To build a production bundle:

```bash
npm run build
npm run preview
```

## Pages
- **Simulator** (`/`) — the main interactive simulation, with both scenarios
  (Without / With Priority Inheritance), full playback controls, live event
  log, statistics, a horizontal timeline, and a bonus CPU Gantt chart.
- **Mars Pathfinder** (`/pathfinder`) — background on the real mission and bug.
- **Theory** (`/theory`) — collapsible OS concept reference cards.
- **About** (`/about`) — editable course/student/professor fields for your
  presentation.

## Project structure

```
src/
  components/   ThreadCard, CPU, Mutex, Queue, Timeline, Controls,
                EventLog, Statistics, Explanation, Navbar, Gantt
  pages/        Home, Theory, MarsPathfinder, About
  data/         scenarios.js — the scripted step-by-step simulation data
  hooks/        useSimulation.js — playback state machine (play/pause/
                step/speed/reset)
```

## How the simulation is built

Rather than a live, non-deterministic scheduler, each scenario is modeled as
an ordered array of full state "frames" (`src/data/scenarios.js`). This
keeps Next/Previous Step, Play/Pause, and Reset simple and perfectly
reproducible — ideal for a classroom demo — while still being easy to read
and extend if you want to add more scenarios or threads.
