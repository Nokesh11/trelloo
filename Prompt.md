# Trello Clone – Fullstack Assignment (STRICT IMPLEMENTATION INSTRUCTIONS)

## Context & Objective

The entire assignment specification is defined in **`Assignment.md`**.

You must:
- Read **Assignment.md in full**
- Implement **every requirement exactly as specified**
- Do NOT skip, simplify, or reinterpret requirements
- Treat this as a **real hiring evaluation**, not a tutorial or demo

The final output must reflect **strong software engineering skills**, production-level thinking, and clean architecture.

The goal is to build a **Trello-like Kanban project management application** that is:
- Feature-complete
- Visually and behaviorally close to Trello
- Architecturally sound
- Easy to explain during technical evaluation

---

## Mandatory Tech Stack (DO NOT CHANGE)

### Frontend
- **React.js**
- Functional components + hooks
- Clean component hierarchy
- Separation of concerns

### Backend
- **Node.js**
- **Express.js**
- RESTful APIs
- Layered architecture (routes, controllers, services, repositories)

### Database
- **PostgreSQL**
- Well-designed relational schema
- Proper foreign keys, constraints, and indexing
- Seeded sample data as required in the assignment

### Drag and Drop
- **@hello-pangea/dnd**
- Smooth interactions
- Correct ordering persistence in database
- No UI glitches or broken states

---

## Core Rules (Very Important)

### 1️⃣ Assignment Compliance (NON-NEGOTIABLE)

- Every **Must-Have** feature from `Assignment.md` must be implemented
- Bonus features should be added where possible to stand out
- **The frontend should be as similar as possible to the real Trello website**
- UI must closely resemble **Trello’s layout, spacing, typography, colors, and interaction patterns**
- Drag-and-drop must be fully functional and persisted in the database

⚠️ **Do not treat UI as secondary** — visual and interaction fidelity to Trello is a key evaluation factor.

---

### 2️⃣ Software Engineering Principles (MANDATORY)

Apply **good engineering practices**, including but not limited to:

- SOLID principles
- Modular and reusable components
- Clear separation between:
  - UI
  - Business logic
  - Data access
- No bloated files or god-components
- Meaningful naming conventions
- Predictable folder structure

---

### 3️⃣ Database Design Expectations

- Schema must support:
  - Boards
  - Lists (ordered)
  - Cards (ordered within lists)
  - Labels (many-to-many)
  - Members (many-to-many)
  - Checklists and checklist items
  - Due dates
- Proper handling of cascading deletes
- Position-based ordering strategy for drag-and-drop
- Database design **will be evaluated critically**

---

### 4️⃣ API Design Expectations

- RESTful endpoints
- Clean request/response contracts
- Validation at API boundaries
- No business logic inside routes
- Proper error handling

---

### 5️⃣ Commit Strategy (CRITICAL)

You **must commit frequently**.

❌ Do NOT:
- Dump all changes in one commit
- Use vague commit messages
- Commit AI-generated code blindly

✅ You MUST:
- Commit after each logical unit of work
- Use meaningful Conventional Commit messages

Examples:
```text
feat: initialize backend project structure
feat: add board and list database schema
feat: implement list CRUD APIs
feat: add card drag-and-drop within list
fix: handle card reorder edge case
docs: add setup instructions to README
