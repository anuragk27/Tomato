# Tomato - Food Delivery Application

A full-stack Food Delivery web application organized as a monorepo.

## Live Demo

Frontend: [https://anuragk27.github.io/Tomato/](https://anuragk27.github.io/Tomato/)

## Project Structure

```text
food-delivery-app/
├── frontend/             # Customer-facing React + Vite web application
├── backend/              # Backend API server (upcoming)
├── admin/                # Admin dashboard application (upcoming)
├── .github/
│   └── workflows/        # CI/CD & GitHub Pages deployment workflows
├── .gitignore
└── README.md
```

## Modules

- **`frontend/`**: React 18 + Vite application for browsing the menu, managing the cart, and placing orders. See [frontend/README.md](./frontend/README.md) for frontend-specific details and screenshots.
- **`backend/`**: Reserved for the backend API and database integration.
- **`admin/`**: Reserved for the restaurant/admin management panel.

## Getting Started

### Frontend

```bash
cd frontend
npm install
npm run dev
```

To create a production build:

```bash
cd frontend
npm run build
```

## Deployment

The frontend is automatically built from the `frontend/` directory and deployed to GitHub Pages (`gh-pages` branch) via `.github/workflows/deploy.yml` on pushes to `main`.
