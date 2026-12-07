<div align="center">

<img src="public/images/Frame_1.png" alt="Khmer E-Invitation Logo" width="96" />

# Khmer E-Invitation · ការអញ្ជើញអេឡិចត្រូនិកបែបខ្មែរ

**Craft and share elegant, interactive Khmer digital invitations for weddings, birthdays, and special celebrations.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![next-intl](https://img.shields.io/badge/i18n-Khmer_%26_English-C9A24B?style=for-the-badge)](https://next-intl.dev/)
[![Netlify](https://img.shields.io/badge/Deploy-Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://www.netlify.com/)

<img src="public/images/divider_2.png" alt="Traditional Khmer Ornamental Divider" width="420" />

[Screenshots](#screenshots) •
[Key Features](#key-features) •
[Tech Stack](#tech-stack) •
[Getting Started](#getting-started) •
[Scripts](#available-scripts) •
[Project Structure](#project-structure) •
[Deployment](#deployment)

</div>

---

## Overview

**Khmer E-Invitation** is a bilingual (**Khmer default `km` / English `en`**) Next.js web application built to honor authentic Cambodian cultural aesthetics—traditional *kbach* ornaments, Khmer calligraphy (`Moul` & `Kantumruy Pro`), and Bakong KHQR gifting—paired with smooth Framer Motion animations, a mobile/iPad-first guest experience, a self-service host dashboard, and a live Admin Template Studio.

---

## Screenshots

### Home & Sample Templates Showcase

<p align="center">
  <img src="docs/screenshots/home.png" alt="Khmer E-Invitation Home Page and Sample Templates Showcase" width="100%" />
</p>

### Mobile Guest Invitation Experience

<table>
  <thead>
    <tr>
      <th align="center">1. 3D Envelope Opening</th>
      <th align="center">2. Invitation Cover</th>
      <th align="center">3. Interactive Invitation</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="docs/screenshots/envelope.png" alt="3D Envelope with Gold Wax Seal" width="260" />
      </td>
      <td align="center">
        <img src="docs/screenshots/invitation-cover.png" alt="Invitation Cover with Guest Greeting" width="260" />
      </td>
      <td align="center">
        <img src="docs/screenshots/invitation-content.png" alt="Full Interactive Invitation and Countdown" width="260" />
      </td>
    </tr>
    <tr>
      <td align="center"><sub>Interactive 3D envelope with embossed wax seal & botanical backdrop</sub></td>
      <td align="center"><sub>Couple display (text names or ornate frame), personalized guest banner & date</sub></td>
      <td align="center"><sub>Parents & formal Khmer invitation, live countdown, calendar, gallery & RSVP</sub></td>
    </tr>
  </tbody>
</table>

---

## Key Features

### Guest Invitation Experience (Mobile & iPad-First)
- **3D Envelope Opening**: Interactive wax-seal envelope animation (`WaxSeal`, `EnvelopeOpening`) before revealing the invitation.
- **Stationary Backdrop & Customizable Opacity**: Supports color-only themes, high-resolution stationary photo backdrops, or embedded YouTube/Vimeo background videos with configurable opacity.
- **Flexible Cover Display**: Hosts can switch the cover between classic **Text Names** and an ornate **Khmer Couple Photo Frame** (`CouplePhotoFrame`), with the framed portrait also showcased above the closing date.
- **Personalized Guest Links**: Encrypted per-guest invitation tokens (`?to=` / token lookup) display custom guest greetings inside `GuestNameFrame`.
- **Rich Cultural Sections**:
  - **Family Invitation**: Side-by-side Groom & Bride parent blocks with formal Khmer or English wording.
  - **Countdown & Khmer Calendar**: Live countdown timer and interactive calendar with `.ics` calendar export.
  - **Rotating Orbit Gallery & Lightbox**: Proportional circular photo orbit (`Gallery`) with full-screen `ImageLightbox`.
  - **Our Story & Ceremony Agenda**: Milestone timeline cards (`OurStory`) and 12-hour ceremonial schedule (`Agenda`).
  - **Venue Directions**: Address block with embedded Google Maps location (`Direction`).
  - **Digital Gift (Bakong KHQR) & RSVP**: Scannable QR code gifting (`DigitalEnvelope`) plus real-time attendance & wishes submission (`RsvpSection`).
  - **Background Music & Auto-Scroll**: Toggleable ambient Khmer wedding music (`useBackgroundMusic`) and gentle auto-scroll.

### Couple / Host Dashboard (`/dashboard`)
- **Bilingual Content Editor**: Side-by-side Khmer & English inputs (`BilingualField`) for couple names, parents, story milestones, agenda items, venue address, and map URL.
- **Cover & Media Management**: Switch cover display mode (`Text` / `Photo Frame`), upload couple portrait, gallery photos, Bakong QR image, and background audio via **Cloudinary** (`src/app/api/upload`).
- **Smart Guest List & Excel Import**: Add/edit/remove guests manually or batch-import from `.xlsx` spreadsheets (`GuestExcelImportModal`) with duplicate handling.
- **Per-Guest Invite Links & QR Codes**: Generate unique encrypted invite links and downloadable QR cards (`GuestQrModal`), track invitation status, and review RSVPs in real time.
- **Draft & Publish Workflow**: Preview changes safely or publish when ready to share.

### Admin Template Studio (`/admin/templates`)
- **Live Interactive Preview**: Real-time `ViewerExperience` preview inside the studio with **Envelope / Cover / Full Invitation**, **Text / Frame**, and **Mobile (`412px`) / iPad (`768px`)** toggles.
- **Theme Customization**: Configure `primary`, `secondary`, `text`, and `background` colors, background opacity (`0%–100%`), background type (`none` / `photo` / `video`), and default audio track.
- **Custom Photo Frame Uploads**: Upload custom transparent PNG/WebP Khmer frames (`frameImageUrl`) with automatic interior contour masking, or reset to the default gold frame.
- **Platform Management**: Admin overview metrics (`/admin`), user role & suspension controls (`/admin/users`), and cascade template cleanup.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 16 (App Router, Turbopack), React 19, TypeScript 5 |
| **Styling & Animation** | Tailwind CSS v4, Framer Motion, Motion, Lucide React |
| **Typography** | Khmer (`Moul`, `Kantumruy Pro`) & Latin (`Playfair Display`, `Inter`) via `next/font` |
| **Internationalization** | `next-intl` v4 — Khmer (`km`, default) & English (`en`) locale-prefixed routes |
| **Backend & Database** | Firebase (Authentication, Cloud Firestore, Firebase Storage rules) |
| **Media & Email** | Cloudinary (image/audio optimization & upload API), Resend (transactional email) |
| **Guest Utilities** | `qrcode` (QR generation), `xlsx` (Excel guest import/export) |
| **Hosting & CI/CD** | Netlify (`@netlify/plugin-nextjs`) |

---

## Getting Started

### Prerequisites

- **Node.js** 20+ and **npm**
- A **Firebase** project (Authentication + Firestore enabled)
- A **Cloudinary** account for media uploads (and optional **Resend** API key for email flows)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd khmer-e-invitation
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Fill in `.env.local` with your credentials from [`.env.example`](.env.example):
   - **App Environment**: `NEXT_PUBLIC_APP_ENV` (`dev` or `uat` to display the corner badge; omit in production)
   - **Firebase**: `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`, `NEXT_PUBLIC_FIREBASE_PROJECT_ID`, `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`, `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`, `NEXT_PUBLIC_FIREBASE_APP_ID`
   - **Cloudinary**: `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`
   - **Resend (Email)**: `RESEND_API_KEY`, `MAIL_FROM`

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   Visit [http://localhost:3000](http://localhost:3000) (automatically redirects to `/km`), or preview a sample template directly at:
   - [http://localhost:3000/km/i/sample-emerald-gold](http://localhost:3000/km/i/sample-emerald-gold)
   - [http://localhost:3000/en/i/sample-royal-kh](http://localhost:3000/en/i/sample-royal-kh)

*(Optional)* Seed sample wedding data into Firestore:
```bash
npm run seed:wedding
```

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production bundle with webpack (`next build --webpack`) |
| `npm start` | Start the production Next.js server |
| `npm run lint` | Run ESLint across the repository |
| `npm run seed:wedding` | Run `scripts/seed-mock-wedding.mjs` to seed sample wedding data |
| `npm run firebase:rules:dev` | Deploy Firestore & Storage rules to the `dev` Firebase project |
| `npm run firebase:rules:uat` | Deploy Firestore & Storage rules to the `uat` Firebase project |
| `npm run firebase:rules:prod` | Deploy Firestore & Storage rules to the `production` Firebase project |

---

## Project Structure

```text
khmer-e-invitation/
├── docs/
│   ├── COMMIT_CONVENTION.md        # Conventional commit rules enforced by .githooks
│   ├── SAMPLE_MOCK_WEDDING_INVITATION.md
│   └── screenshots/                # Live app screenshots used in README
├── messages/
│   ├── km.json                     # Khmer translations (default locale)
│   └── en.json                     # English translations
├── public/
│   └── images/                     # Logos, dividers, frames, cards & ornaments
├── scripts/
│   └── seed-mock-wedding.mjs       # Firestore sample seeding script
└── src/
    ├── app/
    │   ├── [locale]/
    │   │   ├── page.tsx            # Landing page & Sample Templates showcase
    │   │   ├── login/              # Authentication pages
    │   │   ├── i/[invitationSlug]/ # Public invitation & /i/sample-* viewer
    │   │   ├── dashboard/          # Authenticated couple/host editor & guest tools
    │   │   └── admin/              # Admin overview, users & Template Studio
    │   └── api/                    # Upload, delete, audio proxy, auth & map routes
    ├── components/
    │   ├── auth/                   # Auth modals & interactive hero
    │   ├── dashboard/              # Bilingual editors, Excel import, QR & media managers
    │   ├── home/                   # TemplateShowcase, FeatureShowcase & effects
    │   ├── sections/               # EnvelopeOpening, Hero, FamilyInvitation, Gallery, RSVP, Closing...
    │   ├── ui/                     # CouplePhotoFrame, GuestNameFrame, WaxSeal, OrnamentDivider...
    │   └── viewer/                 # ViewerExperience, BackgroundBackdrop, GlassCard, TopBar
    ├── contexts/                   # AuthContext, PaletteContext, ThemeContext
    ├── hooks/                      # useAutoScroll, useBackgroundMusic, useCountdown
    ├── i18n/                       # next-intl routing, navigation & request config
    ├── lib/                        # Firebase SDK, Cloudinary, Excel, Khmer calendar/dates & tokens
    └── types/                      # Shared TypeScript interfaces
```

---

## Commit Convention

Commit messages are validated by a `commit-msg` git hook — see [`docs/COMMIT_CONVENTION.md`](docs/COMMIT_CONVENTION.md). The hook is installed automatically on `npm install` via the `prepare` script (`git config core.hooksPath .githooks`).

## Deployment

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for the `dev` / `uat` / `production` branch mapping, Netlify build configuration, and Firebase environment setup.
