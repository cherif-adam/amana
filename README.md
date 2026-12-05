![Amana: multi-service delivery platform](banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/status-closed%20testing%20on%20Google%20Play-F97316?style=flat" alt="Status">
</p>

> Food, groceries, parcels and bill payments, delivered in Kairouan, Tunisia.
> A real product in pre-launch, also my Master's final-year project (PFE).

**Amana** is made of **4 applications** sharing one backend:

| App | Tech | Role |
|---|---|---|
| 🟠 **Client** | Flutter | Browse shops, order, track the driver live |
| 🟢 **Driver** | Flutter | Receive delivery offers, navigate, confirm pickup and delivery |
| 🔵 **Partner** | Flutter | Restaurants and shops manage menus, orders and promotions |
| 🟣 **Admin** | Next.js + TypeScript | Supervise orders, drivers, partners, commissions and settlements |

> The source code is private (commercial product). This repository presents the architecture and main features. Code walkthrough available for recruiters on request.

## 📊 In numbers

| 4 | 9 | 33 | 66 | 5 |
|:-:|:-:|:-:|:-:|:-:|
| apps | service types | feature modules | SQL migrations | Edge Functions |

## 👨‍💻 My role

Founder and lead developer. I designed the architecture and the database, built the client, driver and partner apps and the admin dashboard, wrote the dispatch and payment logic in PostgreSQL, and handled testing on real devices and Google Play releases. Co-founder [Firas Mzoughi](https://github.com/FirasMzoughi) also contributed features.

## ✨ Main features

**Services:** restaurants, pastry shops, supermarket, flowers, pet shop, gifts, electronics, parcel delivery and bill payment.

**Client app**
- Shop catalog by category, product options and variants, single-shop cart
- Real-time order tracking on a map (Mapbox)
- Loyalty program (stamp card, delivery-fee discounts), happy hours and promo codes
- AI search and AI assistant (natural-language requests)
- Order ratings, favorites, email and Google Sign-In

**Driver app**
- Automatic delivery offers with countdown, accept / refuse
- Prepaid wallet, earnings and settlements
- Push notifications that wake the app even when it is closed

**Partner app**
- Order flow: accept, preparing, ready
- Menu management (with AI menu scanning), opening hours, promotions
- Prepaid wallet, reports and commission statements

**Admin dashboard**
- Live supervision of orders, drivers and partners
- Commission rates, settlements and statements, blocking accounts, audit logs

## 🏗️ Architecture

```mermaid
flowchart LR
    C[Client app - Flutter] --> S
    D[Driver app - Flutter] --> S
    P[Partner app - Flutter] --> S
    A[Admin dashboard - Next.js] --> S
    subgraph S[Supabase]
        DB[(PostgreSQL - RLS and triggers)]
        RT[Realtime]
        EF[Edge Functions - AI search, AI chat, push]
        CRON[pg_cron - dispatch loop]
    end
    EF --> FCM[Firebase Cloud Messaging]
    FCM --> D
    FCM --> P
    FCM --> C
```

- **Flutter** apps with **Riverpod**, feature-first folders, MVVM-inspired structure and the repository pattern
- **Supabase**: PostgreSQL, Auth, Storage, Realtime, Edge Functions (Deno / TypeScript)
- **Business logic in the database**: PL/pgSQL functions and triggers keep the rules on the server side
- **Firebase Cloud Messaging** for push notifications (with a native Kotlin service on Android)

## ⚙️ Technical highlights

**Waterfall driver dispatch.** When an order is confirmed, the system offers it to the nearest eligible driver (search radius 7 km). If the driver does not answer within 10 seconds, the offer moves to the next driver. A pg_cron job rotates expired offers every 5 seconds. Parcels and bills use a broadcast mode instead: free drivers first, then busy drivers, first to accept wins.

**Security.** Row Level Security on all tables with scoped UPDATE policies per role. Guard triggers block invalid status changes (a delivered or cancelled order can't change again). API keys stay server-side in Edge Functions, never in the mobile apps.

**Money flow.** Cash on delivery. Drivers and partners use a prepaid wallet: commissions are deducted automatically when an order is delivered, with low-balance warnings and generated statements.

**Push notifications on aggressive Android ROMs.** A native Android service wakes the driver app quickly enough on devices that kill background apps.

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| Mobile | Flutter, Dart, Riverpod, Mapbox |
| Backend | Supabase, PostgreSQL, PL/pgSQL, pg_cron, Edge Functions (Deno) |
| Web admin | Next.js, TypeScript, Tailwind CSS |
| Notifications | Firebase Cloud Messaging |
| Release | Google Play Console |

## 📌 Status and roadmap

- [x] 4 apps feature-complete for launch
- [x] Client and partner apps in closed testing on Google Play
- [ ] Public launch in Kairouan
- [ ] Multi-shop cart
- [ ] Expansion to other Tunisian cities

## 👥 Team

- **Adam Cherif**: founder and lead developer ([GitHub](https://github.com/cherif-adam) · [LinkedIn](https://www.linkedin.com/in/cherif-adem-a157702a1/))
- **Firas Mzoughi**: co-founder and developer

---

<sub>© 2026 Amana. All rights reserved. This repository contains documentation only.</sub>
