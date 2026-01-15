# Trello Clone - Kanban Project Management

A full-featured Trello-like Kanban project management application built with React, Node.js/Express, and PostgreSQL.

![Trello Clone](https://img.shields.io/badge/status-complete-brightgreen)

## Features

### Core Features ✅
- **Board Management**: Create and view boards with customizable backgrounds
- **Lists Management**: Create, edit, delete, and drag-to-reorder lists
- **Cards Management**: 
  - Create cards with titles and descriptions
  - Drag and drop cards within and between lists
  - Archive/delete cards
- **Card Details**:
  - Add/remove colored labels
  - Set due dates with visual status indicators
  - Checklists with progress tracking
  - Assign team members
- **Search & Filter**:
  - Search cards by title
  - Filter by labels, members, or due date

### Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React.js with Vite |
| Backend | Node.js + Express.js |
| Database | PostgreSQL with Sequelize ORM |
| Drag & Drop | @hello-pangea/dnd |
| Date Handling | date-fns + react-datepicker |

## Project Structure

```
├── backend_2.0/
│   ├── src/
│   │   ├── config/        # Database configuration
│   │   ├── controllers/   # Route handlers
│   │   ├── models/        # Sequelize models
│   │   ├── routes/        # Express routes
│   │   ├── services/      # Business logic
│   │   ├── seeders/       # Sample data
│   │   └── app.js         # Express entry point
│   └── package.json
│
└── frontend_2.0/
    ├── src/
    │   ├── components/    # React components
    │   ├── context/       # React context
    │   ├── services/      # API services
    │   └── App.jsx
    └── package.json
```

## Database Schema

```
boards ─┬── lists ─┬── cards ─┬── checklists ── checklist_items
        │          │          ├── card_labels ── labels
        │          │          └── card_members ── members
        └── labels
```

## Setup Instructions

### Prerequisites
- Node.js (v18+)
- PostgreSQL (v14+)

### 1. Clone the Repository
```bash
git clone <repository-url>
cd Trello_2.0
```

### 2. Backend Setup
```bash
cd backend_2.0
npm install

# Configure database - update .env with your PostgreSQL credentials
# Default: postgres://<your-username>@localhost:5432/trello_clone

# Create database
createdb trello_clone

# Seed sample data
npm run seed

# Start server (runs on port 5001)
npm run dev
```

### 3. Frontend Setup
```bash
cd frontend_2.0
npm install
npm run dev  # Runs on port 5173
```

### 4. Access the Application
Open http://localhost:5173 in your browser.

## API Endpoints

| Resource | Method | Endpoint | Description |
|----------|--------|----------|-------------|
| Boards | GET | `/api/boards` | List all boards |
| | GET | `/api/boards/:id` | Get board with lists & cards |
| Lists | POST | `/api/lists` | Create list |
| | PUT | `/api/lists/reorder` | Reorder lists |
| Cards | POST | `/api/cards` | Create card |
| | PUT | `/api/cards/:id` | Update card |
| | PUT | `/api/cards/:id/labels` | Update card labels |
| | PUT | `/api/cards/:id/members` | Assign members |
| Checklists | POST | `/api/checklists` | Create checklist |
| | POST | `/api/checklists/:id/items` | Add item |
| Search | GET | `/api/search?q=` | Search cards |

## Assumptions Made
- No authentication required (single default user assumed)
- Sample data seeded for demonstration
- Designed for desktop-first experience

## Screenshots

The application features a polished Trello-like interface with:
- Dark theme resembling modern Trello
- Smooth drag-and-drop interactions
- Labels with colored indicators
- Member avatars with initials
- Due date badges with status colors
- Checklists with progress bars

## Author
Built as a Full-Stack SDE Intern Assignment
