# TaskFlow — Task Manager

A clean, minimal task manager built with **vanilla HTML, CSS, and JavaScript** — no frameworks, no dependencies, no build step.

Built as a portfolio/interview project to demonstrate frontend fundamentals: state management, DOM manipulation, localStorage persistence, responsive design, and accessible UI patterns.

![TaskFlow Screenshot](https://via.placeholder.com/900x480/f5f4f0/1a1a18?text=TaskFlow)

---

## Features

- **Three-column kanban board** — To do, In progress, Done
- **Add tasks** with priority levels (High / Medium / Low)
- **Move tasks** forward or backward across columns
- **Edit tasks** — update text, status, priority, and tags via modal
- **Filter by priority** — view only High, Medium, or Low tasks
- **Progress bar** — live completion percentage
- **Dark mode** — respects `prefers-color-scheme`, togglable manually
- **Persistent storage** — all tasks saved to `localStorage`
- **Responsive** — works on mobile and desktop

---

## What this demonstrates (interview talking points)

| Skill | Where |
|---|---|
| State management (no framework) | `tasks[]` array + `render()` pattern |
| DOM diffing strategy | Full re-render on state change, keyed by task ID |
| LocalStorage persistence | `load()` / `save()` with try/catch |
| CSS custom properties | Full dark/light theming via `[data-theme]` |
| CSS animations | `@keyframes slideIn` on task card mount |
| Keyboard accessibility | Enter key to submit, modal ESC/overlay dismiss |
| Component-like thinking | `renderCol()` is a pure function: state → DOM |
| Event delegation | `onclick` on container, propagation control |
| Responsive layout | CSS Grid with `repeat(3, minmax(0,1fr))` → `1fr` on mobile |
| Clean separation of concerns | Data logic vs. render logic vs. UI events |

---

## Getting started

No install needed. Just open the file:

```bash
git clone https://github.com/YOUR_USERNAME/taskflow.git
cd taskflow
open index.html
# or: npx serve .
```

---

## File structure

```
taskflow/
└── index.html    # Everything in one file — intentional for portability
```

The single-file approach is a deliberate choice: it makes the project easy to share, deploy to GitHub Pages, or embed in a CodePen. In a production codebase this would naturally be split into `components/`, `styles/`, and `utils/`.

---

## Possible extensions (to discuss in interviews)

- **React refactor** — each column/card as a component with `useState`
- **Drag-and-drop** — using the HTML5 Drag and Drop API or `@dnd-kit`
- **Due dates** — date picker + overdue highlighting
- **Subtasks** — nested task trees
- **Backend sync** — `fetch()` to a REST API with optimistic UI updates
- **Testing** — Jest unit tests for state logic, Playwright for E2E

---

## Live demo

Deploy to GitHub Pages in one click:

`Settings → Pages → Source: main branch / root → Save`

Your app will be live at `https://Apoorva-sh0107.github.io/taskflow`

---

## License

MIT
