# Monetising BLEEP! (Ad Slots Guide)

BLEEP! includes **3 non-intrusive, CLS-safe ad placements** styled to match the Neo-Brutalist bento layout — none of them cover clues, answer buttons, or controls:

| Placement Key | Location | Standard Size |
|---|---|---|
| `sidebar` | Sticky right rail on desktop (`xl:` and up) | `300 × 250` Medium Rectangle |
| `footerBanner` | Above the footer on all screens | `728 × 90` Desktop / `320 × 50` Mobile |
| `postSession` | After completing a Daily Case or Blitz run | Responsive inline / native banner |

All ad behaviour is controlled in **`src/config/ads.ts`**.

---

## Option A: Turn On Google AdSense

1. Get approved in Google AdSense and create 3 ad units (`sidebar`, `footerBanner`, `postSession`).
2. Paste your verification line into **`public/ads.txt`**:
   ```text
   google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0
   ```
3. Update **`src/config/ads.ts`**:
   ```ts
   export const AD_CONFIG = {
     enabled: true,
     mode: 'adsense',
     adsenseClient: 'ca-pub-1234567890123456',
     slots: {
       sidebar: '1111111111',
       footerBanner: '2222222222',
       postSession: '3333333333',
     },
     ...
   };
   ```
4. Run `npm run build` and redeploy.

---

## Option B: Sell Direct Sponsorships (Med-School Prep, Scrubs, Societies)

Set `mode: 'sponsor'` in **`src/config/ads.ts`** and fill in the `title`, `description`, `ctaLabel`, `badge`, and `url` for each placement. Links automatically include `rel="noopener noreferrer sponsored"`.

---

## Option C: Hide All Ads

Set `enabled: false` in **`src/config/ads.ts`**.
