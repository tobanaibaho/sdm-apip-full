# SDM API Project (Monorepo)

This repository contains both the frontend and backend for the SDM API project.

## Project Structure

```
.
├── backend/          # Laravel PHP Backend
└── frontend/         # Next.js Frontend
```

## Backend (Laravel PHP)

The backend is a Laravel application that provides API endpoints for the frontend.

### Setup
1. Navigate to the backend directory: `cd backend`
2. Install PHP dependencies: `composer install`
3. Copy `.env.example` to `.env` and configure database settings
4. Generate application key: `php artisan key:generate`
5. Run migrations: `php artisan migrate`
6. Start the development server: `php artisan serve`

## Frontend (Next.js)

The frontend is a Next.js application that consumes the backend API.

### Setup
1. Navigate to the frontend directory: `cd frontend`
2. Install Node dependencies: `npm install`
3. Create a `.env.local` file with the backend API URL
4. Start the development server: `npm run dev`

## Development

Both applications can be developed independently but are version controlled together in this monorepo.