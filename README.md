# Supervisor-Student Platform

A web application for managing student projects, supervision, and collaboration, built with Laravel (backend) and Vue.js (frontend).

## Features

- **Role-based Access:** Admin, Supervisor, and Student roles with dedicated dashboards and permissions.
- **Admin System:**
  - Admin dashboard with system stats, recent activity, and quick actions
  - User management: list, create users (with role selection)
  - System status and activity monitoring
- **Supervisor Functionality:**
  - Project and group management
  - Task assignment and progress tracking
  - Messaging and notifications
- **Student Functionality:**
  - View assigned projects and tasks
  - Submit progress updates
  - Group chat and file sharing
- **Messaging System:**
  - Real-time group and direct messaging
  - File attachments
- **Notifications:**
  - In-app notifications for assignments, progress, and messages
- **File Management:**
  - Upload, list, and manage project files

## Tech Stack

- **Backend:** Laravel (PHP)
- **Frontend:** Vue.js (SPA)
- **Database:** MySQL (or compatible)
- **Authentication:** Laravel Sanctum (API token-based)

## Getting Started

### Prerequisites
- PHP >= 8.1
- Composer
- Node.js & npm
- MySQL or compatible database

### Installation

1. **Clone the repository:**
   ```bash
   git clone <repo-url>
   cd supervisor-student-platform
   ```
2. **Install backend dependencies:**
   ```bash
   composer install
   ```
3. **Install frontend dependencies:**
   ```bash
   npm install
   ```
4. **Copy and configure environment files:**
   ```bash
   cp .env.example .env
   # Edit .env to set DB and other credentials
   ```
5. **Generate application key:**
   ```bash
   php artisan key:generate
   ```
6. **Run migrations and seeders:**
   ```bash
   php artisan migrate --seed
   ```
   This will create tables and seed initial data, including an admin user.
7. **Build frontend assets:**
   ```bash
   npm run dev
   ```
8. **Start the development servers:**
   - Backend: `php artisan serve`
   - Frontend: `npm run dev` (if using Vite)

## Usage

- **Admin Login:** Use the seeded admin credentials to log in. Access the admin dashboard at `/admin-dashboard`.
- **Supervisor/Student Login:** Use respective credentials to access their dashboards and features.
- **API:** All API endpoints are protected by `auth:sanctum` middleware. Admin endpoints are restricted to admin users only.

## Project Structure

- `app/Http/Controllers/Api/Admin/` — Admin API controllers
- `resources/js/components/Admin/` — Admin Vue components (dashboard, sidebar, user management)
- `resources/js/components/Supervisor/` — Supervisor Vue components
- `resources/js/components/Student/` — Student Vue components
- `routes/api.php` — API routes
- `resources/js/router/index.js` — Frontend routing and guards

## Contributing

Pull requests are welcome! Please open issues for bugs or feature requests.

## License

This project is open-sourced under the MIT license.
