![Amana: multi-service delivery platform](banner.png)

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/Google_Play-closed_testing-F97316?style=flat&logo=googleplay&logoColor=white" alt="Google Play">
  <img src="https://img.shields.io/badge/iOS-TestFlight-0D96F6?style=flat&logo=apple&logoColor=white" alt="TestFlight">
</p>

> Meals, shopping, parcels between individuals and bill payments, in one app, starting in Kairouan, Tunisia.
> A real product in pre-launch, also my Master's final-year project (PFE).

**Amana** is made of **4 applications** sharing one backend:

| App | Tech | Role |
|---|---|---|
| 🟠 **Client** | Flutter (Android & iOS) | Find shops and dishes with AI, order, track the driver live |
| 🟢 **Driver** | Flutter (Android & iOS) | Receive delivery offers, deliver, follow earnings |
| 🔵 **Partner** | Flutter (Android & iOS) | Restaurants and shops manage orders, menus and promotions |
| 🟣 **Admin** | Next.js + TypeScript | Supervise the platform and tune it without a new release |

> The source code is private (commercial product). This repository presents the product, its architecture and its main technical choices. Code walkthrough available for recruiters on request.

## 📱 Screenshots

![Client app: AI assistant, cart, live tracking, loyalty card](screens-client.jpg)

![Driver and partner apps: active delivery, earnings, live orders, promotions, analytics](screens-driver-partner.jpg)

![Admin dashboard: live overview and live driver map](screens-admin.jpg)

## 📊 In numbers

| 4 | 9 | 18 + 23 | 25 | 66 | 5 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| apps | service types | driver + partner screens | admin pages | SQL migrations | Edge Functions |

## 👨‍💻 My role

Founder and lead developer. I designed the architecture and the database, built the client, driver and partner apps and the admin dashboard, wrote the dispatch and money rules in PostgreSQL, integrated the AI features, and handled testing on real phones and store releases. Co-founder [Firas Mzoughi](https://github.com/FirasMzoughi) also contributed features.

## ✨ Main features

**Services:** restaurants, supermarket, pastry shops, flowers, pet shop, gifts, electronics, parcels between individuals and bill payment (water, electricity, internet).

**Client app**
- AI assistant in 4 languages (Tunisian Derja, Arabic, French, English), by text, photo or voice
- AI search by text or by photo of a dish ("nheb pizza a9all mn 20 dt")
- Live driver tracking on Google Maps
- Loyalty card: 5th delivery at half price, 10th delivery free
- Parcels with photo proof and a handover code, bill payment by a driver

**Driver app**
- Delivery offer with 30 seconds to accept
- Route on the map, online / offline mode
- Prepaid wallet, earnings and commission details
- Parcel handover proof (photo, GPS, code)

**Partner app**
- Live orders: accept, preparing, ready
- AI menu scan: a photo of the paper menu fills the catalog
- Happy Hour and percentage promotions, opening hours
- Wallet, commissions, reports and analytics

**Admin dashboard (25 pages)**
- Live overview and live driver map
- Commission rates, dispatch radius and promotions, changed without a new app release
- Driver validation, account blocking, disputes and parcel vouchers, finances

## 🏗️ Architecture

```mermaid
flowchart LR
    C[Client app - Flutter] --> S
    D[Driver app - Flutter] --> S
    P[Partner app - Flutter] --> S
    A[Admin dashboard - Next.js] --> S
    subgraph S[Supabase]
        DB[(PostgreSQL - RLS and triggers)]
        AU[Auth - JWT]
        RT[Realtime]
        EF[Edge Functions - AI, push]
        CRON[pg_cron - dispatch loop]
    end
    EF --> AI[OpenRouter / Gemini]
    EF --> FCM[Firebase Cloud Messaging]
    FCM --> D
    FCM --> P
    FCM --> C
```

- One backend, one source of truth for 4 clients: PostgreSQL, Auth, Realtime, Storage and Edge Functions on **Supabase**
- **Flutter** apps (MVVM-inspired, Riverpod, repository pattern), **Next.js** admin
- Business rules live in the database (PL/pgSQL functions and triggers), not in the apps
- **Firebase Cloud Messaging** for push notifications, **Google Maps** for maps and routes

## ⚙️ Technical highlights

**1. Dispatch: finding the right driver, even if one refuses.** The order is offered to the nearest free driver (about 7 km). The driver has 30 seconds to accept; on refusal or silence the offer moves to the next driver. If nobody is found, the radius grows up to 20 km (set by the admin). A scheduled job re-sends expired offers every 10 seconds. Parcels and bills use a broadcast by zones instead: the first driver to accept gets it. If two drivers accept at the same time, the database keeps the first.

**2. Money rules enforced by the database.** Delivery: 3.5 DT for 3 km, then +0.5 DT per km by road (5 DT flat for supermarket and bills). On delivery the database takes 10% commission from the merchant and 23% of the delivery fee from the driver, from prepaid wallets; a wallet at zero blocks the account automatically. Loyalty discounts are paid by the platform: the driver always keeps the same amount.

**3. Security: everyone sees only their own data.** Every request carries a JWT, Row Level Security filters every read and write by role, and secret keys (database service key, AI keys) never ship inside the apps.

**4. Parcel proof.** An electronic pickup voucher records each step: photos, GPS position, server time and a 4-digit handover code (only its hash is stored). The client can open a dispute for 24 hours.

**5. Reliable AI.** The apps never call the AI provider directly: Edge Functions keep the keys, call Gemini 2.5 Flash through OpenRouter and fall back to Gemini directly if it fails. For search, the AI only understands the request: dishes and prices always come from the database.

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| Mobile | Flutter, Dart, Riverpod, Google Maps |
| Backend | Supabase, PostgreSQL, PL/pgSQL, pg_cron, Edge Functions (Deno / TypeScript) |
| Web admin | Next.js, TypeScript, Tailwind CSS |
| Services | Firebase Cloud Messaging, Gemini 2.5 Flash via OpenRouter |
| Release | Google Play Console, TestFlight |

## 📌 Status and roadmap

- [x] 4 apps connected to one live backend
- [x] Client, driver and partner apps in closed testing on Google Play and TestFlight
- [x] Automated tests passing on the 4 apps, end-to-end trials on real phones
- [ ] Production release on the stores
- [ ] Host the admin dashboard online
- [ ] Expand beyond Kairouan

## 👥 Team

- **Adam Cherif**: founder and lead developer ([GitHub](https://github.com/cherif-adam) · [LinkedIn](https://www.linkedin.com/in/cherif-adem-a157702a1/))
- **Firas Mzoughi**: co-founder and developer

---

<sub>© 2026 Amana. All rights reserved. This repository contains documentation only.</sub>
