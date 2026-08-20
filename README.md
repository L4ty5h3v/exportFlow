# Vade Finance

Invoice financing marketplace for exporters and investors, with Solana settlement and a Next.js product surface.

[Live domain](https://vade.finance) · [App](https://vade.finance/app) · [Docs](https://docs.vade.finance)

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs&logoColor=white)
![Solana](https://img.shields.io/badge/Solana-settlement-14F195?logo=solana&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-PostgreSQL-2D3748?logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-BullMQ-DC382D?logo=redis&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-deployed-black?logo=vercel&logoColor=white)

## Overview

Vade Finance is a compliance-oriented invoice financing prototype. Exporters submit trade invoices, the platform verifies and lists them, investors fund verified deals, and repayment is tracked through a shared on-chain/off-chain lifecycle.

The repository is organized as a product demo rather than a code dump: the landing page, app shell, backend APIs, database schema, Solana program specs, and deployment docs all tell one delivery story.

## Tech stack

Next.js 16 · React 19 · TypeScript · Solana · Anchor · PostgreSQL · Prisma · Redis / BullMQ · Docker · Vercel

## Architecture

```mermaid
flowchart LR
  Exporter[Exporter] --> Web[Next.js app]
  Investor[Investor] --> Web
  Payer[Payer] --> Web

  Web --> API[Route Handlers / Backend]
  API --> DB[(PostgreSQL + Prisma)]
  API --> Queue[(Redis + BullMQ)]
  API --> Program[Solana program]

  Program --> Chain[(Solana devnet / settlement)]
```

## What this project demonstrates

- product thinking around invoice financing and repayment lifecycle design
- a clean separation between frontend UX, backend orchestration, and chain settlement
- deterministic status transitions and human-readable business states
- a demo-ready flow with docs, runbooks, and repeatable local setup
- portfolio-ready presentation for full-stack, Web3, and DevOps-minded reviewers

## How it works

1. Exporter creates an invoice and uploads supporting documents.
2. Platform verifies the documents and risk signals.
3. Verified invoices are listed for investors.
4. Investor funds the invoice.
5. Repayment is recorded and the investor claims payout.

The primary statuses are:
`Submitted -> Verified -> Listed -> Funded -> Repaid -> Claimed`

## Deployment

- Frontend and app shell live in `src/app`
- Backend APIs are implemented as Next.js Route Handlers under `src/app/api/v1/*`
- PostgreSQL schema is managed in `prisma/schema.prisma`
- The Solana demo program lives under `contracts/vade_finance`
- Deployment and domain routing are configured for `vade.finance`, `app.vade.finance`, and `docs.vade.finance`

Runbooks:

- `docs/BACKEND_SETUP.md`
- `docs/DEVNET_DEMO_RUNBOOK.md`
- `docs/CONTRACT_INTERFACE.md`
- `docs/CONTRACT_STATE_MACHINE.md`

## Quick start

```bash
cp .env.example .env.local
npm install
npm run dev
```

Then open:

- `http://localhost:3000` for the landing page
- `http://localhost:3000/app` for the application shell
- `http://localhost:3000/docs` for the docs site

## Repository structure

- `src/app` — landing page, app shell, and docs pages
- `src/components` — UI sections and product modules
- `src/lib/server` — auth, RBAC, invoice, queue, and validation logic
- `prisma/schema.prisma` — PostgreSQL schema
- `contracts/vade_finance` — Solana/Anchor program and related demo code
- `docs` — backend setup, devnet runbook, and contract/state specs
