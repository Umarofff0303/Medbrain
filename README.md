# MedBrain — Medical Assessment & Testing Platform (MVP)

A full-stack medical testing and exam preparation platform built with **React (Vite)**, **Node.js / Express**, and **Supabase (PostgreSQL)**.

> Detailed setup notes and schema walkthrough are also available in [Medbrain/README.md](Medbrain/README.md).

## Core Flows

- **Student Flow:** Login → select Faculty → Direction → Topic → timed test session with auto-submit on timeout → score & per-question review.
- **Admin Flow:** Login → Faculty / Direction / Topic CRUD → test builder with time limits & publish controls → attempts & statistics overview.

## Repository Structure

```text
Medbrain/
├── Medbrain/
│   ├── frontend/   # React + Vite web client
│   ├── backend/    # Node.js + Express REST API + Supabase SQL schema
│   └── README.md   # Detailed Uzbek documentation & demo credentials
└── README.md
```

## Quick Start

1. Run `Medbrain/backend/supabase/schema.sql` in your Supabase SQL Editor.
2. Configure `backend/.env` and `frontend/.env` from their `.env.example` templates.
3. Start backend & frontend terminals:

```bash
cd Medbrain/backend && npm install && npm run dev
cd Medbrain/frontend && npm install && npm run dev
```
