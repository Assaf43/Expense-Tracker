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

React 19 + Vite 7 app split across four components in `src/`:

| File | Responsibility |
|---|---|
| `App.jsx` | Owns `transactions` state; passes data and callbacks down |
| `Summary.jsx` | Computes and displays totalIncome, totalExpenses, balance |
| `TransactionForm.jsx` | Owns form field state; calls `onAdd(transaction)` on submit |
| `TransactionList.jsx` | Owns filter state; renders filtered transaction table |

**Data flow:** `transactions` array lives in `App` and flows down as props. `TransactionForm` builds the new transaction object and calls `onAdd`; `App` appends it to state. `Summary` and `TransactionList` each derive what they need locally from the `transactions` prop.

**State ownership:**
- `App` — `transactions: { id, description, amount, type, category, date }[]`
- `TransactionForm` — `description`, `amount`, `type`, `category`
- `TransactionList` — `filterType`, `filterCategory`

**Known intentional issues (part of the course):**
- **UI:** Minimal styling only; layout and visual design are meant to be improved.

**Seed data note:** Transaction #4 ("Freelance Work") is seeded as `type: "expense"` but has `category: "salary"` — this appears to be a data bug in the hardcoded initial state.
