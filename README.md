# Ratio’d

A real-time polling application with a React frontend and a separate backend.

## Preview

[![Ratio’d landing page with an interactive sample poll](screenshots/preview.jpg)](screenshots/preview.jpg)

The screenshot shows the landing page. Google sign-in, poll storage, and multi-user updates need the backend services.

## Local development

Install dependencies with `pnpm install` from the repository root.

- Start the web interface with `pnpm --dir apps/frontend dev`.
- Start the backend with `pnpm dev:backend` after configuring its database and messaging services.

The frontend lives in `apps/frontend`. Its routes cover the landing page, individual polls, and the authenticated dashboard.
