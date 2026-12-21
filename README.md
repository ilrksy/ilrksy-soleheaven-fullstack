# SoleHaven

A photography marketplace prototype with buyer and seller views. Browse a listing, save it to a wishlist and compare the same inventory in the seller dashboard.

**Vite · React · TypeScript · GSAP · Motion · Firebase**

## Run locally

Use Node.js 22 and npm from the repository root.

Configure [the Firebase client](src/lib/firebase.ts) for your own development project and review [the Firestore rules](firestore.rules) before testing writes.

```sh
npm ci
npm run dev
```

Open the local URL printed in the terminal. Use sample listings and test accounts.

## Where to make changes

| File | Responsibility |
| :--- | :--- |
| [`src/lib/firebase.ts`](src/lib/firebase.ts) | Firebase client configuration |
| [`src/components/ListingDetailModal.tsx`](src/components/ListingDetailModal.tsx) | Listing preview |
| [`src/components/CartWishlistModal.tsx`](src/components/CartWishlistModal.tsx) | Cart and saved items |
| [`src/components/SellerDashboard.tsx`](src/components/SellerDashboard.tsx) | Seller tools |

Run `npm run build` to generate the production files in `dist/`.
