# Hotel Booking Sync (HotelBookingSaaS)

A multi-tenant SaaS backend + dashboard that keeps a hotel's **Property Management System (PMS)** and its **online travel agencies (OTAs)** in sync — bookings, rooms and availability — in near real time.

I built this from a problem I deal with every day as a front-office lead at a boutique hotel in Amman: the same booking has to travel between Booking.com / Expedia, a channel manager and the PMS, and when one link breaks the hotel overbooks or shows the wrong price.

## What it does

- **Pluggable PMS / channel adapters** behind one interface (`IHotelPmsAdapter`, `IOTAAdapter`): Sky Horizon, Oracle Opera, Mews and Channex implementations, created through a factory (`PmsAdapterFactory`).
- **Background sync jobs** with Hangfire (`SyncHangfireJob`) and a sync log for every run.
- **Webhooks** endpoint to receive booking events from the channel manager.
- **Real-time updates** to the dashboard through SignalR (`/hubs/booking`).
- **Security**: JWT authentication, per-hotel encrypted storage of PMS/OTA credentials (`EncryptionService`), health checks (`/health`), structured logging with Serilog.
- **Onboarding flow** for a new hotel: connect PMS → connect OTAs → first sync.

## Architecture

```mermaid
flowchart LR
  OTA[OTAs / Channel manager] -- webhooks --> API
  API[ASP.NET Core Web API] --> Sync[BookingSyncService]
  Sync --> F[PmsAdapterFactory]
  F --> SH[Sky Horizon] & OP[Opera] & MW[Mews] & CX[Channex]
  Jobs[Hangfire jobs] --> Sync
  API --> DB[(SQL Server / SQLite)]
  API -- SignalR --> UI[React + TypeScript dashboard]
```

## Tech stack

| Layer | Tools |
|---|---|
| Backend | C#, ASP.NET Core Web API (.NET 8), Entity Framework Core |
| Data | SQL Server (production), SQLite (local / mobile dev) |
| Jobs & realtime | Hangfire, SignalR |
| Frontend | React 18, TypeScript, Redux Toolkit, Vite, Tailwind, Recharts |
| Tests | xUnit, Moq, FluentAssertions — adapter and service tests (`src/HotelBookingSaaS.Tests`) |

## Project structure

```
src/HotelBookingSaaS.API/
  Adapters/      PMS & OTA adapters (interfaces, base class, implementations)
  Controllers/   Auth, Hotels, Bookings, Credentials, Onboarding, Webhooks
  Services/      Booking sync, auth, encryption, adapter factory
  Jobs/          Hangfire sync job
  Hubs/          SignalR booking hub
  Models/ DTOs/ Data/ Middleware/
src/HotelBookingSaaS.Tests/   unit tests
frontend/                     React dashboard
```

## Run locally

```bash
# API
cd src/HotelBookingSaaS.API
dotnet run            # or: ASPNETCORE_ENVIRONMENT=Termux dotnet run  (uses SQLite, no SQL Server needed)

# Tests
dotnet test

# Dashboard
cd frontend && npm install && npm run dev
```

Secrets in `appsettings.json` are placeholders — set `Jwt:Key` and `Encryption:Key` through environment variables or user-secrets before running.

## Status

Work in progress. The adapters are written against each vendor's documented API shape; real connections need vendor API credentials.

---
Built by **Ahmad Alatrash** — [LinkedIn](https://linkedin.com/in/ahmad-alatrash726)
