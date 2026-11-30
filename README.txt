ICE & ACHAAR MANAGER — ANDROID-FIRST PWA STARTER

Included:
- index.html: app
- manifest.webmanifest: installable web-app metadata
- sw.js: service worker that caches the app shell for offline launches
- icon-192.png and icon-512.png: app icons

Business features:
- Add unlimited products with name, category, unit cost, selling price, opening stock and low-stock threshold.
- Edit products and add stock.
- Record sales with payment method; sold quantity is deducted automatically.
- Prevent sales above available stock.
- Record operating expenses such as sugar, transport, electricity and packaging.
- Record stock purchases against a product, increasing stock and updating weighted-average unit cost.
- Dashboard, low-stock warnings, sales history and all-time sales/cost/gross/net reporting.
- Export and import a JSON backup.

OFFLINE / INSTALLATION:
This is an offline-first Progressive Web App. To install it on Android, host the folder on an HTTPS static host (for example GitHub Pages or another HTTPS web host), open its HTTPS address in Chrome while online once, then choose Install app / Add to Home screen. The service worker caches the app shell. After that first load, the app can open without internet and records are stored locally on that device.

The app is not yet synchronised between phone and PC. Cross-device sync needs a secure shared backend and should be added as a separate stage. Do not assume phone records automatically appear on a PC. Use Export backup and keep a copy in a safe location. Import backup replaces the current local data.

ACCOUNTING NOTES:
- Stock purchases are shown separately as stock-purchase cash outflow and are not also deducted as an operating expense in estimated net profit.
- Cost of goods sold is calculated from the product's saved unit cost at the time of sale.
- When a product's cost changes due to a stock purchase, a weighted average unit cost is calculated from current stock and the new purchase total.
- Homemade product recipes/ingredient usage are not automatically costed yet. Set a realistic unit cost for each finished product until recipe costing is added.

TESTING CHECKLIST:
1. Add a product with opening stock.
2. Record a sale and confirm stock falls by the sold quantity.
3. Try selling more than available stock; it should be blocked.
4. Record an operating expense such as sugar.
5. Record a stock purchase against a product and confirm stock rises.
6. Export a backup, then test importing it.
7. Install from HTTPS and test launching in airplane mode.
