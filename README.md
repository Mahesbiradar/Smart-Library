# Smart Library

A library management system built for C. Byre Gowda Institute of Technology, covering the full flow of running a college library — cataloguing books, issuing/returning them, tracking overdue fines, and giving admins and students their own dashboards.

## About the Project

Smart Library is a front-end web application (HTML, CSS, vanilla JavaScript) that models a complete library workflow entirely in the browser, using `localStorage` as its data store. It was built as a fully working prototype of a real library system, with the same entities, validation rules, and screens a production system would need — user accounts tied to a University Serial Number (USN), a book catalogue with search and filtering, and an issue/return cycle with automatic due dates and fines.

## Preview

- **Public pages** — home/search (`index.html`), full book catalogue (`books.html`), about page (`about.html`)
- **Auth pages** — login, registration with USN validation, and password reset (`login.html`, `register.html`, `reset.html`)
- **Student dashboard** (`user/`) — personal borrowing stats, transaction history, self-service returns, and profile editing
- **Admin dashboard** (`admin/`) — library-wide stats, full book inventory management, transaction monitoring, and an issue/return console

## Key Features

- Role-based login for students and admins, with session timeout
- Book CRUD with search by title/author/ISBN/category and CSV import/export
- Issue/return system with a 15-day borrowing period and automatic per-day overdue fines
- Admin dashboard with at-a-glance stats (books, users, issued, overdue)
- Student profile management, including password change with current-password verification
- Responsive glassmorphism UI with role-aware navigation

## Tech Stack

HTML5, CSS3, JavaScript (ES6+), browser `localStorage` for persistence. A companion Python script (`smartlib_audit_refactor.py`) is included as a codebase auditing/refactor tool.

## Project Structure

- `index.html`, `books.html`, `about.html`, `login.html`, `register.html`, `reset.html` — top-level pages
- `user/` — student dashboard and profile pages
- `admin/` — admin dashboard, books manager, transactions, issue/return
- `js/app.js` — core data models and storage
- `js/` — additional modules for auth, UI/navigation, page logic, and admin functionality
- `css/` — styling
- `assets/`, `book data/` — images and seed book data
- `Smart_Library_Codebase_Analysis.md` — a detailed internal review of the codebase and roadmap for turning it into a full backend-powered system

## Getting Started

This is a static site with no build step — open `index.html` in a browser, or serve the folder with any static file server.

## Known Limitations

Everything currently runs on `localStorage`, so there is no shared backend, database, or server-side security yet. See `Smart_Library_Codebase_Analysis.md` for the full list of what would be needed to move this into production (a real database and API layer, hashed passwords, and standard web security protections).
