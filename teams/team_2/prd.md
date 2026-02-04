# Product Requirements Document (PRD)

> **Instructions:** This is your team's project specification. Fill in the sections below to define what you're building.

---

## Project Overview

**Project Name:** First Month @ Cursor — Action Items

**One-line Description:** A single-page to-do app for tracking action items to complete during your first month as a salesperson at Cursor.

**Type:** Web App (single-page, runs in browser)

---

## Guidelines

### Keep It Small!
- Your MVP should be buildable in **10 minutes** by one person
- Think "proof of concept" not "production ready"
- If it sounds ambitious, make it simpler

### Good Project Ideas
- A simple Chrome extension (e.g., changes page colors, adds a button)
- A single-page web app (e.g., a counter, a todo list, a timer)
- A typing-speed game that measures your words per minute

### Bad Project Ideas (Too Big!)
- Anything with a database
- Anything requiring authentication
- Anything with multiple pages/screens
- Anything that "needs" an API

---

## Team Members & Tasks

> **Important:** Each team member MUST have their own task. Tasks should be independent features that can be built in parallel without stepping on each other's toes.

| Name | Task | Description |
|------|------|-------------|
| _[Name 1]_ | Due date display | Show an optional due date on each action item (e.g. "By Week 2") |
| _[Name 2]_ | Filter: Show All / To Do / Done | Add buttons or tabs to filter the list by status |
| _[Name 3]_ | Clear completed button | Add a "Clear completed" button that removes all done items at once |
| _[Name 4]_ | Item count in header | Show "X of Y action items" or progress text in the header |
| _[Name 5]_ | Week labels (Week 1–4) | Add optional week grouping or labels so items can be tied to Week 1–4 |

### Task Guidelines
- Each task should add something **visible** to the project
- Tasks should be **independent** — no dependencies on other tasks
- Think: new button, new section, new color scheme, new text, etc.
- Everyone should be able to work at the same time without conflicts

---

## Base MVP (Phase 2)

> **One person** creates the foundation that everyone else builds on.

**What the MVP includes:**
- Single page with a list of action items (pre-loaded with first-month Cursor sales items: onboarding, training, shadowing calls, account list, intro meetings, outreach, CRM logging, manager 1:1, standups, ramp checklist).
- Add new action items via an input and "Add" button.
- Mark an item as done (checkbox) or not done; done items stay in the list but appear completed (e.g. strikethrough).
- Remove an item (e.g. delete or "×" button).
- Persist the list in the browser (e.g. `localStorage`) so it survives refresh.

**What it does NOT include:**
- Due dates or week labels.
- Filtering (Show All / To Do / Done).
- "Clear completed" in one click.
- Fancy header stats (e.g. "X of Y"); a simple count is fine in the MVP.

---

## Feature Slots (Phase 3)

> These are the features team members will add. Design them to be **independent** so people can work in parallel.

### Feature 1: Due date display
- **Assigned to:** _[Team member]_
- **Description:** Each action item can show an optional due date (e.g. "By Week 2" or a date). Add a way to set/display it (dropdown or text) and show it next to the item. Stored with the item in state/localStorage.
- **Files to modify/create:** Component(s) that render a single todo item; state shape (e.g. add `dueDate` or `dueWeek`); `initialTodos.js` or equivalent if you seed defaults.

### Feature 2: Filter (Show All / To Do / Done)
- **Assigned to:** _[Team member]_
- **Description:** Add filter controls (e.g. three buttons or tabs: "All", "To do", "Done"). The list shows only items matching the selected filter. Default can be "To do" or "All".
- **Files to modify/create:** Main app/container component (filter state + rendering filtered list); optional small `FilterTabs.jsx` or similar.

### Feature 3: Clear completed button
- **Assigned to:** _[Team member]_
- **Description:** Add a "Clear completed" button that removes all items marked as done in one click. Confirm or undo is optional for MVP.
- **Files to modify/create:** Main app component (handler + button in UI); ensure persistence (localStorage) is updated when list changes.

### Feature 4: Item count in header
- **Assigned to:** _[Team member]_
- **Description:** In the header area, show progress text such as "3 of 10 action items" or "3 done, 7 to do" so the user sees at a glance how many items are left.
- **Files to modify/create:** Header section in the main app (e.g. `App.jsx` or `Header.jsx`); use existing todo state, no new data model.

### Feature 5: Week labels (Week 1–4)
- **Assigned to:** _[Team member]_
- **Description:** Allow action items to be associated with a week (Week 1, 2, 3, or 4). Display items grouped or labeled by week (e.g. "Week 1" section with items underneath). New items can pick a week; existing items can be edited to add a week.
- **Files to modify/create:** Data shape (e.g. `week` on each item); list rendering (group by week); add/edit UI for week (dropdown or buttons); `initialTodos.js` if you add default weeks to seed data.

---

## Success Criteria

- [ ] MVP runs locally
- [ ] Each team member has merged at least one PR
- [ ] All features work together without breaking the app
