# ATS Optimizer — Web frontend

Adaptive Thermal-Storage & Heat Pump Optimizer, built as an academic Google Cloud simulation assignment at the University of Vaasa (2025).

## Project overview

This React/TypeScript interface supports exploring simulated heat-pump scheduling, building thermal behaviour and energy demand flexibility. The completed assignment integrated a FastAPI backend with a dashboard, device registration and management, forecast views, comfort-risk analysis and demand-response simulation.

- [Frontend interface (Vercel)](https://ats-optimizer-cloud.vercel.app/)
- [Backend repository](https://github.com/you-soof/ATS-Optimizer_Cloud) — source code on the master branch

**Current status:** The frontend remains hosted for portfolio review. The Google Cloud backend and services were intentionally disconnected after the assignment was graded to avoid recurring charges. Consequently, backend-dependent screens do not provide live results. This is a simulation prototype, not an operational energy-control service.

## Architecture

- Frontend: Vite, TypeScript, React, shadcn/ui and Tailwind CSS.
- Backend: FastAPI; physics-based building thermal model, daily schedule optimisation and simulated comfort/demand-response analysis.
- The assignment was developed with AI assistance, integration work and troubleshooting, as documented in the submitted report.

## Local frontend development

```bash
npm install
npm run dev
```

These commands start the interface only; they do not reconnect or provision cloud services. Any operational figures from the assignment are illustrative estimates rather than measured real-world savings. No physical device or grid control is claimed.
