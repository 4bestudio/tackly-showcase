<img src="assets/banner.jpg" alt="Tackly – Giv dit rideudstyr nye eventyr" width="100%">

# Tackly

**Denmark's peer-to-peer marketplace for horse riders.** Buy and sell used riding equipment, chat with the seller, and agree on the deal inside the app.

Live on the **App Store** and **Google Play** since autumn 2026. Built and run solo under my company, [4bestudio](https://4bestudio.com).

[![App Store](https://img.shields.io/badge/App_Store-Download-000?logo=apple&logoColor=white)](https://apps.apple.com/dk/app/id6827721554)
[![Google Play](https://img.shields.io/badge/Google_Play-Download-2F6B3F?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=dk.equilo.app)
[![Website](https://img.shields.io/badge/tackly.dk-Visit-6B8F5E)](https://tackly.dk)

> The source code is private. This repo shows what the product looks like and how it's built.

---

## The app

<table>
  <tr>
    <td align="center"><img src="assets/app-feed.jpg" width="200"><br><sub>Browse the feed</sub></td>
    <td align="center"><img src="assets/app-listing.jpg" width="200"><br><sub>Listing details</sub></td>
    <td align="center"><img src="assets/app-filters.jpg" width="200"><br><sub>Category and size filters</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/app-create.jpg" width="200"><br><sub>Create a listing</sub></td>
    <td align="center"><img src="assets/app-chat.jpg" width="200"><br><sub>Chat with buyers and sellers</sub></td>
    <td align="center"><img src="assets/app-profile.jpg" width="200"><br><sub>Seller profiles and ratings</sub></td>
  </tr>
</table>

**Features**
- Listings with up to 5 photos, categories and subcategories, size, colour and condition
- Search, filters and sorting across the whole marketplace
- Fixed price or open for offers, with offers sent in the chat
- Real-time messaging with push notifications
- Favourites synced across devices
- Sold flow where the seller picks the buyer and the buyer confirms receipt
- Sign in with Apple, Google or e-mail
- Reporting, warnings and an in-app support inbox
- Over-the-air updates, so fixes ship without a store release

## The website – [tackly.dk](https://tackly.dk)

<img src="assets/web-desktop.jpg" alt="tackly.dk hero with the stable doors" width="100%">

<table>
  <tr>
    <td width="72%"><img src="assets/web-desktop-2.jpg" alt="Latest listings on tackly.dk"></td>
    <td align="center"><img src="assets/web-mobile.jpg" width="200"></td>
  </tr>
  <tr>
    <td><img src="assets/web-how-desktop-2.jpg" alt="How Tackly works"></td>
    <td align="center"><img src="assets/web-how-mobile.jpg" width="200"></td>
  </tr>
</table>

Landing page with an animated stable-door intro, a live feed of the newest listings, a how-it-works guide, and shareable listing pages that open in the app.

## Admin and moderation – admin.tackly.dk

A separate staff web app on the same backend (no screenshots, since it shows real user data):
- Role-based login for moderators and admins
- Dashboard with marketplace and moderation metrics
- Report handling with full chat context, photos, history and internal notes
- Shared support inbox with assignment, priority and status
- Actions: hide images, remove listings, warn, suspend, ban, change roles, all written to an audit log

---

## Tech stack

| Part | Built with |
|---|---|
| **Mobile app** | React Native, Expo (Router, EAS Build, EAS Update), TypeScript, Reanimated |
| **Backend** | Supabase: PostgreSQL, Row Level Security, RPCs, Auth, Storage, Edge Functions |
| **Notifications** | Expo push, Firebase Cloud Messaging, APNs, triggered by database webhooks |
| **Website** | Vite, Cloudflare Pages and Pages Functions |
| **Admin** | React 19, TypeScript, Vite, React Router, Radix, Vitest and React Testing Library |

**Engineering notes**
- **Security in the database.** Every rule (who can read a chat, edit a listing, see staff notes) is enforced with Postgres RLS and server-side functions, not only in the app.
- **Reproducible schema.** The schema lives in versioned SQL migrations, each tested on staging before production.
- **Shipping.** The app is published to both stores, with separate update channels for TestFlight and production.
- **Compliance.** GDPR account deletion, EU DSA trader information, and Danish-language store listings.

---

<sub>© 2026 4bestudio · Tackly is a product of <a href="https://4bestudio.com">4bestudio</a>, built by <a href="https://github.com/mforbeskr">@mforbeskr</a> · <a href="https://mforbeskr.github.io">Portfolio</a></sub>
