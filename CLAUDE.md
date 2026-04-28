# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

This is the starter project for a [Claude Code course](https://codewithmosh.com/p/claude-code). It intentionally contains a bug, poor UI, and messy code that are fixed progressively throughout the course.

## Commands

```bash
npm install       # Install dependencies (required before first run)
npm run dev       # Start dev server at http://localhost:5173
npm run build     # Production build
npm run lint      # Run ESLint
npm run preview   # Preview production build
```

There is no test runner configured.

## Architecture

This is a single-file React 19 + Vite 7 app. All logic lives in `src/App.jsx` — there are no separate components, hooks, or utility files.

**Known intentional issues (part of the course):**
- **Bug:** `amount` is stored as a string in state, so `totalIncome` and `totalExpenses` use string concatenation instead of numeric addition (the `reduce` sums are wrong).
- **UI:** Minimal styling only; layout and visual design are meant to be improved.
- **Code quality:** Everything is in one monolithic component with no separation of concerns.

**State in `App`:**
- `transactions` — array of `{ id, description, amount, type, category, date }`
- Form fields: `description`, `amount`, `type`, `category`
- Filter fields: `filterType`, `filterCategory`

**Data flow:** All state and derived values (totals, filtered list) are computed inline inside the single `App` component on every render. No context, reducers, or external state management.

**Seed data note:** Transaction #4 ("Freelance Work") is seeded as `type: "expense"` but has `category: "salary"` — this appears to be a data bug in the hardcoded initial state.
