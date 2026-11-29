<div align="center">

  <img src="public/bizearch-logo.png" alt="Bizearch.in" width="280" />

  # Bizearch.in

  ### *Hyperlocal Direct-Connect Commerce & Community Network*
  **Find • Connect • Grow**

  [![Next.js](https://img.shields.io/badge/Next.js-16.4-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
  [![React](https://img.shields.io/badge/React-19.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
  [![Node.js](https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
  [![Status](https://img.shields.io/badge/Platform-Production_Ready-success?style=for-the-badge)](https://bizearch.in)

  <p align="center">
    <b>A mobile-first neighborhood commerce ecosystem bridging local consumers, verified merchants, and field agents with zero middleman commissions.</b>
  </p>

  [Explore Platform](#-core-capabilities) • [System Architecture](#-system-architecture) • [Quick Start](#-quick-start) • [Unified Portals](#-the-5-unified-workspaces) • [Contributing](CONTRIBUTING.md)

</div>

---

## 🌟 Overview

**Bizearch.in** re-imagines local town discovery and commerce. Instead of traditional aggregators that charge 15–30% cuts and isolate buyers behind call-center queues, Bizearch connects local shoppers directly to verified neighborhood businesses via **one-tap WhatsApp messaging** and **direct phone dialers**.

The platform incorporates consumer discovery, peer-to-peer used goods sales, local employment hiring, business ad sponsorship, on-ground field agent networks, and citizen emergency dispatch into one cohesive web application.

---

## 🚀 Core Capabilities

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            BIZEARCH ECOSYSTEM                               │
├───────────────────┬───────────────────┬───────────────────┬─────────────────┤
│   Direct Connect  │  Pre-Owned Goods  │  Local Employment │  Emergency SOS  │
│  1-Tap WhatsApp   │  C2C Used Product │  Zero-Fee Jobs    │  GPS Coordinate │
│  & Direct Calling │  Sales Marketplace│  Directory Board  │  Safety Network │
└───────────────────┴───────────────────┴───────────────────┴─────────────────┘
```

- **💬 Zero-Commission Direct Connect:** Customers contact shop owners directly via pre-formatted WhatsApp chat inquiries or phone calls with zero intermediary markups.
- **📍 Real-Time "Open Now" Engine:** Intelligent scheduling engine validates live business operating hours and displays dynamic status indicators.
- **🎯 Self-Serve Billboard Engine:** Local businesses book high-visibility banner billboard slots above search, marquee tickers, and spotlight video placements with verified impression analytics.
- **📦 Pre-Owned C2C Marketplace:** Residents buy and sell gently-used items with seller-controlled editing and removal permissions.
- **💼 Verified Local Jobs Directory:** Local businesses recruit delivery partners, technicians, accountants, and retail cashiers with direct candidate reach.
- **🚨 1-Tap Emergency SOS Network:** Emergency coordinate dispatch supporting national response lines (112, 108) and custom emergency contacts.
- **🌐 5-Language Regional UI:** Instant multilingual switching across English, Tamil (`தமிழ்`), Kannada (`ಕನ್ನಡ`), and Telugu (`తెలుగు`).

---

## 🏛️ The 5 Unified Workspaces

Bizearch unites every community stakeholder into one unified responsive interface:

| Workspace | Target Audience | Primary Functionality |
| :--- | :--- | :--- |
| **Discover** | Public Shopper | Hyperlocal search, radius filter, category browsing, direct WhatsApp/call ordering. |
| **Customer** | Registered Citizen | Order history, active quotes, personal pre-owned item management, order cancellation. |
| **Business** | Local Merchant | Storefront profile, catalog editor, inbound lead tracking, ad billboard booking. |
| **Agent** | Field Sales Partner | Merchant onboarding pipeline, verification checks, referral commission tracker. |
| **Company** | Platform Admin | Merchant verification KYC, ad slot governance, activity audit logs, SOS response. |

---

## 📊 Comparison Matrix

| Dimension | Legacy Aggregators (Justdial / Swiggy) | Bizearch.in |
| :--- | :--- | :--- |
| **Commission Model** | 15% – 30% per order or heavy lead costs | **Zero Commission** on direct sales |
| **Customer Reach** | Masked call loops & synthetic IVR | **Direct 1-tap WhatsApp & Phone Dialer** |
| **Scope of Services** | Single vertical (food OR directory) | **Businesses + Pre-Owned + Jobs + SOS** |
| **Ground Operations** | Disjointed third-party contractors | **Integrated Field Agent Portal & Commission Tracking** |
| **Accessibility** | English-dominant UI | **Native South Indian Regional Languages** |

---

## 🛠️ System Architecture

```mermaid
flowchart TD
    subgraph Client["Unified Next.js Frontend"]
        A[Discover Portal]
        B[Customer Workspace]
        C[Merchant Portal]
        D[Agent Portal]
        E[Company Admin Console]
    end

    subgraph Core["Next.js Server & API Routes"]
        F["/api/businesses"]
        G["/api/ads/bookings"]
        H["/api/used-products"]
        I["/api/jobs"]
        J["/api/customers/sos"]
        K["/api/orders"]
    end

    subgraph Storage["Persistence & Integrity Engine"]
        L[(Persistent Stores & JSON Engine)]
        M[(Audit & Activity Logging)]
        N[(Media Uploads & Static Assets)]
    end

    Client --> Core
    Core --> Storage
```

---

## 💻 Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router & Turbopack)
- **Library:** [React 19](https://react.dev/)
- **Language:** [TypeScript 5](https://www.typescriptlang.org/)
- **Styling:** Responsive Custom CSS Engine with CSS Grid & Flexbox
- **Persistence:** Durable Local File Engine with ACID safety routines
- **Deployment:** Docker & Standalone Node.js Containerization

---

## ⚡ Quick Start

### Prerequisites
- **Node.js:** `20.x` or higher
- **npm:** `10.x` or higher

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Jishnu-Support/neighborly-marketplace.git
   cd neighborly-marketplace
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure Environment Variables:**
   ```bash
   cp .env.example .env
   ```
   *(Ensure production secrets like `NEIGHBORLY_AUTH_SECRET` are configured in `.env`)*

4. **Launch the Development Server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

5. **Production Build & Verification:**
   ```bash
   npm run typecheck
   npm run build
   npm run start
   ```

---

## 📁 Repository Directory Layout

```text
neighborly-marketplace/
├── .github/                 # GitHub Actions workflows & issue templates
│   ├── workflows/ci.yml     # Automated CI pipeline (typecheck & build)
│   ├── ISSUE_TEMPLATE/      # Structured issue forms
│   └── pull_request_template.md
├── app/                     # Next.js App Router application
│   ├── api/                 # REST API endpoints (businesses, ads, jobs, sos)
│   ├── components/          # Reusable UI components & modals
│   ├── lib/                 # Shared domain logic, auth, storage, validation
│   ├── home-client.tsx      # Core interactive marketplace client application
│   ├── layout.tsx           # Root viewport & HTML layout
│   └── page.tsx             # Server-rendered entrypoint
├── public/                  # Public assets, brand logos, icons, certificates
├── scripts/                 # Utility scripts & maintenance routines
├── CONTRIBUTING.md          # Community contribution guidelines
├── SECURITY.md              # Security vulnerability reporting policy
├── package.json             # Project dependencies & scripts
└── tsconfig.json            # Strict TypeScript configuration
```

---

## 🛡️ Security & Privacy

For vulnerability reporting or security audits, please review [SECURITY.md](SECURITY.md). Never submit sensitive production credentials or customer details in public pull requests or issues.

---

<div align="center">
  <sub>Built with pride for local communities • Powered by <b>Jishnu Infotech</b></sub>
</div>
