# Pixel Hills

**Pixel Hills** is an interactive virtual learning lab for **Chemistry**, **Biology**, and **Physics**, built with React + Vite + TypeScript. The marketing landing page includes promotional offers and volume-discount tiers for schools, enterprises, and governments.

# live demo:
https://wondrous-sopapillas-dc4d45.netlify.app/

## Features

### Chemistry (complete)
- **Interactive periodic table** with all 118 elements, laid out on the real 18-column grid (including the lanthanoid/actinoid rows and placeholders).
- **Category legend filter** — click a category (alkali metals, noble gasses, etc.) to highlight it and dim the rest.
- **Element detail** — click any element to open an enlarged, animated Bohr-model atom with atomic number, mass, electron shells and a short description.
- **Reaction Lab** — switch to reaction mode, pick **two elements**, and watch an animation of the atoms combining into a product, complete with a balanced equation and energy note (exothermic/endothermic). ~20 classic reactions are included (e.g. `2Na + Cl2 -> 2NaCl`, `2H2 + O2 -> 2H2O`).

### Biology — Human Anatomy Explorer
- **Body-system explorer** — a detailed front-view SVG silhouette with five selectable systems: Cardiovascular, Respiratory, Digestive, Nervous, and Skeletal. Selecting a system highlights it and dims the rest.
- **Organ drill-down** — with a system active, click an organ (heart, lungs, brain, spine, stomach, etc.) to read its fundamental purpose, a 3-step physiological cycle, and inter-system dependencies.
- **System Bridge demo** — a "Demo: CO Warning" button triggers a carbon-monoxide alert banner; "Simulate Impact" shows how CO affects the cardiovascular and respiratory systems, tinting the affected organs.

### Physics (early preview)
- **Projectile motion simulation** — adjust angle, speed and gravity with live sliders and watch the trajectory + a ball animate, with computed range, max height and flight time.
- A roadmap card lists the next planned simulations (circuits, waves, optics).

### Geography — Discover Rwanda
- **Interactive map** — a geographically accurate, clickable map of Rwanda's five provinces, rendered from real ADM1 boundary data ([geoBoundaries](https://www.geoboundaries.org), CC BY 4.0) fetched at runtime and projected to SVG. Falls back to a schematic if offline.
- **Province & district explorer** — browse the five provinces (Kigali City, Northern, Southern, Eastern, Western), each with its districts and capital.
- **Tourism highlights** — filterable cards for top attractions (Volcanoes NP, Akagera, Nyungwe, Lake Kivu, King's Palace, Kigali Genocide Memorial, and more) by province and category.

### Plans — Study plans by level
- Choose a difficulty level (**Foundations**, **Intermediate**, **Advanced & Complex**) and follow a guided study track per subject, with topics, duration, and outcomes. Tracks link straight into the interactive modules.

### Dashboard (accounts, courses, enrollment)
- **Mock auth** — sign up or log in as a **student** or **teacher**. Accounts and sessions are stored in `localStorage` (no backend; passwords are stored in plain text and are for demo use only).
- **Students** — browse the course catalog, enroll/leave courses, and see "My Courses".
- **Teachers** — publish standalone courses (title, description, subject, and a list of lessons), see how many students enrolled, and delete their courses.
- **Demo teacher login:** `teacher@lab.dev` / `teach123`. A few starter courses are seeded on first run.

> The data layer in `src/data/store.ts` is intentionally isolated so it can later be swapped for a real backend/API without touching the UI.

## Getting started

```bash
npm install
npm run dev
```

Then open the printed local URL (usually `http://localhost:5173`).

### Build for production

```bash
npm run build
npm run preview
```

## Project structure

```
src/
  components/
    AtomModel/       # reusable animated Bohr-model atom
    Layout/          # top nav + page chrome
  data/
    elements.ts      # all 118 elements (typed)
    reactions.ts     # curated reaction dataset
    organs.ts        # organ data for biology
  pages/
    Home.tsx
    Chemistry/       # periodic table, element detail, reaction lab
    Biology/         # anatomy viewer + organ panel
    Physics/         # projectile simulation + roadmap
```

## Roadmap
- Chemistry: more reactions, reaction categories, search.
- Biology: full organ set and additional body layers, zoomable regions.
- Physics: circuits, waves and optics simulations.
- Platform: accounts, saved progress, and quizzes.
