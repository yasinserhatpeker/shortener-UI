# Shortener UI

Vue 3 + TypeScript frontend for the [Shortener API](https://github.com/yasinserhatpeker/shortener-API), a URL shortener built with Django REST Framework.

> **Status:** work in progress. The project setup, routing, navigation and a typed API client are in place; the pages are being built.

## What's Included

- **Typed API client** generated from the backend's OpenAPI schema with `openapi-typescript-codegen`, covering auth (register, login, refresh, logout) and URL endpoints.
- **Routing** with Vue Router: Home, Login and Register pages, with lazy-loaded auth pages.
- **Navigation bar** component.
- **Styling** with Tailwind CSS v4.
- **Environment-based configuration** for the API base URL.

## Tech Stack

| Area | Technologies |
|---|---|
| Framework | Vue 3 (`<script setup>`), TypeScript |
| Routing | Vue Router |
| HTTP | Axios, generated OpenAPI client |
| Styling | Tailwind CSS |
| Build | Vite, vue-tsc |

## Project Structure

```
src/
├── components/     # Navbar
├── views/          # Home, Login, Register
├── router/         # Route definitions
└── services/api/   # Generated API client (core, models, services)
```

## Getting Started

**Requirements:** Node.js and a running [Shortener API](https://github.com/yasinserhatpeker/shortener-API)

```bash
cp .env.example .env    # VITE_API_BASE_URL=http://localhost:8000/api
npm install
npm run dev
```

The app runs at `http://localhost:5173`.

To regenerate the API client after the backend schema changes:

```bash
npx openapi-typescript-codegen --input ../shortener-API/schema.json --output src/services/api --client axios
```
