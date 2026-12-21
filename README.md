<div align="center">
<a name="readme-top"></a>

![SoleHaven](./cover.png)

<img src="./logo.svg" width="60" height="60" alt="">

# SoleHaven

A photography marketplace prototype with buyer and seller views. Browse a listing, save it to a wishlist and compare the same inventory in the seller dashboard.

[Quick start](#quick-start)  ·  [Walkthrough](#walkthrough)  ·  [Source guide](#source-guide)  ·  [Production build](#production-build)

[Visit website](https://ilrksy-soleheaven-fullstack-liart.vercel.app) · [Portfolio](https://ilrksy.com/)

<kbd>Vite</kbd> <kbd>React</kbd> <kbd>TypeScript</kbd> <kbd>GSAP</kbd> <kbd>Motion</kbd> <kbd>Firebase</kbd>

</div>

<!-- tour -->
## Preview

[![SoleHaven](./tour.png)](./sample.mp4)

[Watch the sample video](./sample.mp4) · [Open the full preview](./tour.png)

Local preview with external requests blocked. Remote media and account data may be absent.

### How to use this project

1. Configure the development services and use a test account.
2. Browse the sample listings and open a product detail.
3. Return to the catalogue and check navigation without completing a real payment.

<!-- /tour -->

---

## Quick start

Use Node.js 22 and npm from the repository root.

Configure [the Firebase client](src/lib/firebase.ts) for your own development project and review [the Firestore rules](firestore.rules) before testing writes.

```sh
npm ci
npm run dev
```

Open the URL printed in the terminal.

## Walkthrough

Use sample listings and test accounts.

## Source guide

| File | Responsibility |
| :--- | :--- |
| [`src/lib/firebase.ts`](src/lib/firebase.ts) | Firebase client configuration |
| [`src/components/ListingDetailModal.tsx`](src/components/ListingDetailModal.tsx) | Listing preview |
| [`src/components/CartWishlistModal.tsx`](src/components/CartWishlistModal.tsx) | Cart and saved items |
| [`src/components/SellerDashboard.tsx`](src/components/SellerDashboard.tsx) | Seller tools |

## Production build

Run `npm run build` to generate the production files in `dist/`.

<p align="right"><a href="#readme-top">↑ Back to top</a></p>
