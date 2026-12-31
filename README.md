# VPS Lab Website

A diagnostic laboratory website for **VPS Lab (Watrap, Tamil Nadu)** built with **Next.js 14**, **React 18**, and **Tailwind CSS**, deployed on Vercel.

**Live Site:** [https://vps-lab-website.vercel.app](https://vps-lab-website.vercel.app)

## Problem Statement

Local diagnostic laboratories need a fast, mobile-friendly web presence where patients can browse available lab tests, view operating hours/location, and book home sample collection without complex account registration.

## Proposed Solution

A static/SSR Next.js web application with centralized configuration (`lib/site-config.js` and `lib/tests.js`) that formats booking requests directly into pre-filled WhatsApp messages (`wa.me`).

## Features

- **Service & Test Directory**: Categorized lab tests driven by `lib/tests.js`.
- **WhatsApp Booking Flow**: Client-side booking form that builds a structured WhatsApp message without requiring a backend database.
- **Responsive Design**: Mobile-first layout with Tailwind CSS.
- **Centralized Config**: Single config file (`lib/site-config.js`) for contact details, hours, and gallery images.

## Technology Stack

- Next.js 14 (`^14.2.35`), React 18, Tailwind CSS 3, PostCSS, Vercel

## Architecture

```mermaid
flowchart LR
    User["Patient Browser"] --> Next["Next.js Pages (Home, Services, About, Contact)"]
    Next --> Config["lib/site-config.js & lib/tests.js"]
    Next -->|Booking Submit| WA["WhatsApp (wa.me deep link)"]
```

## Folder Structure

```text
├── components/     # Layout, Header, Footer, About, and UI sections
├── lib/
│   ├── site-config.js  # Lab name, 10-digit phone, address, hours, image paths
│   └── tests.js        # Categorized test catalog
├── pages/
│   ├── index.js        # Home page
│   ├── services.js     # Test catalog
│   ├── about.js        # About & photo gallery
│   └── contact.js      # Booking form & contact info
└── public/             # Static assets
```

## Prerequisites & Running Locally

- Node.js 18+

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Deployment

Deployed on Vercel (`https://vps-lab-website.vercel.app`). Any push to `main` triggers an automatic Vercel production build (`npm run build`).

## Known Limitations & Future Improvements

- Bookings are sent via WhatsApp rather than persisted in a database; integrating with the **LabCare** Spring Boot API is a planned next step.
- Real lab photos can be added to `public/images/` and referenced in `lib/site-config.js`.
- Screenshots: `TODO` — add desktop/mobile screenshots to `docs/`.

## License

MIT — see [LICENSE](LICENSE).
