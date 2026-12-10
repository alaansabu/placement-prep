# crumpled — a paper-style to-do app (learning project)

## How to work with me
- I'm a beginner learning React. **Do not write whole features for me.**
- Teach one small step at a time: explain the concept, give me a short exercise, let me write the code.
- When I'm stuck, give a hint first; show code only if I ask for it.
- When I paste an error, explain *why* it happened before suggesting a fix.
- After each step, ask me 2–3 quick questions to check I understood.
- Review my code when I ask, and point out what a senior developer would change.

## Stack
- React + Vite (`npm create vite@latest crumpled -- --template react`)
- react-router-dom for two pages
- Plain CSS with CSS variables; no UI library
- localStorage for saving (no backend)

## Design
- Pale beige crumpled-paper background (#ece7dc), cream paper cards (#faf8f3) slightly tilted
- Ink #2b2b2b, accent blue #3d5a80, ball blue #2f7fc1
- Fonts: Fraunces (headings, light/italic), IBM Plex Mono (body); lowercase copy
- Crumpled paper balls drawn as SVG (feTurbulence + feDisplacementMap + feDiffuseLighting)

## Pages
- `/` About: nav, hero headline "write it down. crumple it when it's done." + three paper balls (white, blue, white), sample list card, "how it works" (jot / tick / crumple), quote, footer
- `/todo` Todo: input + add, filters (all / to do / done), task list (tick turns into a small blue ball, delete), "crumple finished" button, **the pile**: finished tasks become paper balls; clicking a ball unfolds a note showing the task, with "put back on list" and "crumple again"

## Structure
```
src/
  main.jsx, App.jsx
  pages/        About.jsx, Todo.jsx (owns state)
  components/   Nav, PaperBackground, PaperBall, TaskInput, FilterBar,
                TaskList, TaskItem, Pile, UnfoldedNote
  hooks/        useLocalStorage.js
  styles/       index.css
```

## State (in Todo.jsx)
- tasks: [{ id, text, done }]
- crumpled: [{ id, text }]
- filter: "all" | "open" | "done"
- openId: id of the unfolded ball or null
- Visible tasks are derived from tasks + filter, not stored.

## Build order (track progress here)
- [ ] 1. Static About page: JSX, components, CSS
- [ ] 2. Router with two pages
- [ ] 3. TaskList from a hard-coded array: props, map, key
- [ ] 4. TaskInput adds tasks: useState, controlled input
- [ ] 5. Toggle, delete, filter: immutable array updates
- [ ] 6. useLocalStorage hook: useEffect, custom hooks
- [ ] 7. Pile + UnfoldedNote: conditional rendering
- [ ] 8. PaperBall SVG + polish
