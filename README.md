# Coupon catalogue

`coupons.json` is the source for the hosted coupon catalogue used by the Pro screen.

- Live URL: `https://learnerfvs.github.io/fs-notifier-coupons/coupons.json`
- Hosted repo: `learnerfvs/fs-notifier-coupons` (public GitHub Pages, branch `main`, root).
- App configuration: `COUPON_CATALOGUE_URL` in the git-ignored repo-root `local.properties` (non-secret BuildConfig field).
- Validation: `validFrom` is inclusive and `validUntil` is exclusive (UTC). The launch code `SUPPORT` (50% off) runs from `2026-12-01T00:00:00Z` until `2027-04-01T00:00:00Z`, i.e. valid through 31 March 2027. It maps both tiers: `pro_unlock` → `pro_unlock_50` and `pro_plus` → `pro_plus_50`. The legacy `productId` field stays `pro_unlock_50` so older app builds keep their Pro discount; the `products` map takes precedence in v2.
- Codes are aliases for Play products, never secrets. The app reads this catalogue; no user identifiers are sent.

To publish an update, edit `store/coupons/coupons.json`, then update `coupons.json` in `learnerfvs/fs-notifier-coupons` on `main` and confirm the live URL returns the new file. Never include prices in the catalogue beyond the relative `percentOff`; the Pro screen always shows real Google Play prices.
