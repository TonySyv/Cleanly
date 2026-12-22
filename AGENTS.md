# Cleanly agent instructions

Global rules live in `/home/nas-agent/AGENTS.md` and `/home/nas-agent/workspaces/AGENTS.md`. This file holds project facts only.

## Goal

Android app for booking cleaning, maintenance, and related services, with backend APIs and optional web UI for providers/admin. See `README.md` and `PROJECT_DOCUMENTATION.md`.

## Stack

- Android: Kotlin, Jetpack Compose, MVVM, Hilt, Room (`app/`).
- Backend: API and database for users, services, bookings (`backend/`).
- Web: optional admin/provider UI (`web/`).

## Layout

- `app/` — Android client
- `backend/` — production API (see `backend/README.md`)
- `backend-mock/` — mock API for local dev
- `web/` — admin/provider web (`web/README.md`)
- `PLAN.md`, `DECISIONS.md` — milestones and choices

## Verification

From project root after significant Kotlin changes: `./gradlew assembleDebug` (see `.cursor/rules/android-build-verify.mdc`).

## Constraints

- Branch from `develop`; PRs target `develop`.
- Payment provider and Render deploy details: `backend/README.md`. Do not commit secrets.