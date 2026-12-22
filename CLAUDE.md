# Apex Homes LLC — Developer Reference

## What This App Is
Single-file (`index.html`) property management web app for a house-flipping business. No build toolchain — all HTML, CSS, and JavaScript are inline. Deployed on GitHub Pages, syncs data to Supabase every 5 seconds. ~6700 lines.

## Deployment
- **Live site:** tml828.github.io/apex-homes
- **Repo:** github.com/tml828/apex-homes
- **Deploy branch:** `main` — GitHub Pages auto-deploys on every push to main
- **Push directly to main** — no PRs needed unless explicitly requested
- **NOT on Netlify** — fully removed, GitHub Pages only

## Architecture

### Data Layer
All data lives in one Supabase table: `apex_data`, single row with `id='main'`.

Global variables (populated by `loadData()` on startup):
```
propData   — property details, settings, mileage, calendar, contractors, balance sheet
extra      — expenses per property key (e.g. extra['bradford'], extra['general'])
tasks      — task array
propImgs   — property photo URLs keyed by property name
window._mileage — mileage trip log array
```

Supabase anon credentials are hardcoded in the file — **do not remove them** (public by design; RLS protects data). The Anthropic key is NOT hardcoded — see Critical Rule 2.

### Properties
ALL properties are built dynamically via `buildPropPage(key)` — no hardcoded pages.
Bradford, Boston, and Warblers are stored in `propData` like any other property.
At startup, `loadData().then()` calls `getPropKeys().forEach(k => buildPropPage(k))`.
`buildPropPage(key, force=false)` — pass `force=true` to rebuild (used by `saveEditProp` so address changes reflect).
Property keys are always lowercase, no spaces.

### Sync
- `save()` — writes to localStorage immediately, then debounces a Supabase push (5s)
- `autoSyncPull()` — runs every 5 seconds, pulls from Supabase if hash changed
- **Never call `save()` before `loadData()` completes** — caused data loss once

---

## Critical Rules (DO NOT BREAK)

1. **`html { width:100vw !important }`** — must stay. Without it the page collapses to 16px wide and goes blank. Never add `html` to any `.ico` selector.

2. **Anthropic key is NEVER hardcoded** (changed 2026-12-15) — the old hardcoded key was found in the public repo and disabled by Anthropic. Never put an Anthropic key in code or git. `getApiKey()` reads localStorage `apex_anthropic_key` and auto-clears the revoked key. Since 2026-12-18 the key also syncs with the signed-in account in its own Supabase row `id='secrets'` (`pushApiKeyToCloud` / `pullApiKeyFromCloud`), so a device that loses it (iOS deletes site data) gets it back after sign-in. Never put the key in the `main` payload, backups or exports. `SB_KEY` (Supabase anon key) stays hardcoded — it is public by design and protected by RLS.

3. **Async upload functions** — `handleExpReceipt`, `handleEditExpReceipt`, `uploadToStorage`, `processReceiptImage` must ALL be `async`. Without it, `await` silently returns `undefined` and uploads fail silently.

4. **Modal scroll** — `openModal()` uses `body{overflow:hidden}`, NOT `body{position:fixed}`. The fixed version causes scroll jump and broken modal scroll on iOS.

5. **Mileage onclick IDs need quotes** — `onclick="deleteMileage('${t.id}')"` — single quotes inside required. Without them JS treats the ID as an undefined variable.

6. **`prop-img-inp` must be in real body** — `<input type="file" id="prop-img-inp">` must be a real DOM element, not inside a template literal. It's at the bottom of the file.

7. **`propDefaults` must be empty** — `var propDefaults = {}`. Never put property data there. All data comes from Supabase.

8. **Sync interval is 5 seconds** — `setInterval(autoSyncPull, 5000)`. Do not increase.

9. **No `overflow-x:hidden` on html element** — only on `body`. On `html` it collapses the page.

10. **`renderQ` uses two ID patterns** — `getElementById("sq-"+p) || getElementById("scan-queue-"+p)`. Both exist. Do not remove either fallback.

11. **Lightbox `#m-lbox` must always center** — needs `align-items:center !important; justify-content:center !important`. The global `.mo` rule overrides to `flex-end` on mobile. The ID rule overrides it back.

12. **Supabase RLS is ENABLED — auth session required for all data access.** The `apex_data` table has Row Level Security with a policy allowing only the `authenticated` role. The anon `SB_KEY` alone can no longer read/write the table or upload to storage (public read on `apex-media` remains). All Supabase requests MUST go through `sbHeaders()` / `sbToken()` (which use the logged-in session token from localStorage `apex_auth`, falling back to `SB_KEY`). Never replace `sbToken()` with `SB_KEY` in Authorization headers — uploads and sync will silently fail. The login screen (`#login-screen`, `doLogin`, `sbLogin`, `sbRefreshAuth`) handles email/password sign-in; sessions auto-refresh every 60s and `sbFetch` retries once on 401.

---

## Auth / Security

- **Supabase Auth**: user account (apexhomes100@gmail.com) created in Supabase dashboard → Authentication → Users. Login screen appears when no session in localStorage `apex_auth`. "Continue without signing in" sets `apex_login_skipped` — with RLS on, skipping means no data loads.
- **RLS policy on `apex_data`**: `authed_full_access` — `for all to authenticated using (true) with check (true)`.
- **Storage `apex-media` bucket**: Public read (SELECT) kept so photo/receipt URLs display; anon INSERT/UPDATE policies deleted; authenticated-only write policy (`bucket_id = 'apex-media'`).
- **PIN screen** still gates the UI after login (sessionStorage `apex_unlocked`); Cloud Account card on Company tab shows sign-in status with Sign In/Out button (`updateAuthStatus`).
- **Emergency unlock**: if locked out, run `alter table apex_data disable row level security;` in Supabase SQL Editor.

---

## Key Functions Reference

### Navigation
- `showPage(btn, id)` — switches active page tab
- `showProp(p)` — navigates to a property page (builds it first if needed)
- `goBack()` — returns to dashboard

### Data Helpers
- `getPropKeys()` — returns all property keys (excludes `_` prefixed keys)
- `getProp(p)` — returns merged property object (propDefaults + propData)
- `allE(p)` — returns all expenses for a property from `extra[p]` (BEXP migration complete — hardcoded data deleted)
- `eTotal(p, yr)` — sum of expenses for property, optionally filtered by year. Credits are negative.
- `propPurchase(p, yr)` — purchase price, filtered by sale year (COGS in year of sale)
- `propSold(p, yr)` — sale price, filtered by year
- `propAllin(p)` — purchase + all expenses (no year filter)
- `propNetProfit(p)` — sold - purchase - expenses
- `propROI(p)` — (sold - cost) / cost * 100
- `incomeTotal(yr)` — sum of other income entries for year

### Expenses
- `openAddExp(p)` / `saveExp()` — add expense to property p
- `openEditExpByIndex(p, origIdx)` / `saveEditExp()` — edit expense
- `openAddCr(p)` / `saveCr()` — add credit/refund (stored with `credit:true`)
- `delExpByIndex(p, idx)` — delete expense
- `triggerCSVImport(pid)` / `importExpCSV(event, pid)` — bulk import from CSV file
  - CSV columns (header optional, auto-detected): `amount`, `date`, `description`, `category`, `vendor`
  - Amounts taken as absolute value; `MM/DD/YYYY` / `MM-DD-YY` dates normalized to `YYYY-MM-DD`
  - Rows missing a valid amount or readable date, or duplicating an existing amount+date, are skipped; reports added vs skipped count
  - `parseCSVLine(line)` — handles quoted fields and commas inside quotes

### Mileage
- `addMileage()` — logs a trip to `window._mileage`
- `renderMileage()` — displays trips filtered by `taxYear` (a trip belongs to the year of its START date)
- `saveMileage()` — persists to localStorage and propData
- Rate stored in `propData._mileageRate` (default 0.725 IRS 2026)

### Tax / Financials
- `taxYear` — global, set by year buttons, triggers `refreshSite()`
- `exportTaxCSV()` — full Schedule C CSV with per-property breakdown, categories, contractors
- `exportTaxPDF()` — full printable PDF with same data
- `updateBalanceSheet()` — reads cash/loans/payable inputs, calculates equity = assets - liabilities
- Dashboard net profit formula (realized): `(soldRevenue + otherInc) - soldAcquisitions - soldPropExp(ALL years for each sold property) - generalExp(tax year) - mileDeduction - assetDed - assetInt + soldMeals*0.5` — only sold properties' costs count; unsold property renovation expenses excluded
- Tax page net profit formula (Schedule C): `(revenue + otherInc) - acquisitions - totalExp - mileDeduction - assetDed - assetInt + mealsAll*0.5`, where `totalExp = taxDeductibleExp(taxYear)`. Flip inventory rule: rehab categories (`CAP_CATS`: Labor / Contractor, Materials & Supplies, Painting, Plumbing, Electrical, Permits & Fees, Landscaping, Equipment / Truck Rental, Closing Costs) are capitalized and deducted in the property's SALE year; carrying costs (property tax, insurance, utilities, HOA, interest), overhead and general expenses are deducted when paid. `taxPropExp(p,yr)` per property; `taxInventory(yr)` = purchase + capitalized rehab on properties unsold at year end (Tax page "Ending inventory"). Used by Tax page, P&L, `exportTaxPDF`, `exportTaxCSV`

### W-9 / Contractors
- W-9 checkbox shows ONLY when category = "Labor / Contractor" AND amount >= $600
- Contractors tab shows ONLY expenses where `e.w9 === true`
- Same filter applies in CSV and PDF exports

### Sync / Save
- `save()` — localStorage + debounced Supabase push
- `loadData()` — loads from localStorage first, then Supabase
- `autoSyncPull()` — every 5s, hash-checked before applying, blocked by `_pushPending` flag while a save is in flight
- `_mergeReceipts(cloudExtra)` — re-attaches local base64 receipt images stripped by cloud copy; called in `loadData` and `autoSyncPull`
- `saveHourlyBackup()` — saves a timestamped cloud snapshot (id=`backup-{ts}`), keeps only 7 most recent; guards against empty propData
- `restoreCloudBackup(id)` / `restoreBackup(file)` — both POST to Supabase synchronously, then reload (never rely on debounced `save()` before a reload); both restore propImgs
- `extendRecurringExpenses()` — startup; groups recurring entries by `recurId` (fallback `description|category|freq`), extends each series from its latest entry through today

### Receipt Scanning
- `handleExpReceipt(file)` — processes receipt for new expense modal
- `processReceiptImage(file, crop)` — resizes/crops image, returns base64
- `_cropToReceipt(canvas)` — auto-crops to receipt paper area using brightness projection (called with `crop=true`)
- `scanExpReceipt(file, b64, mime)` — sends to Claude API via `_aiFetch` (Fable 5.2 → Opus 5.5 → Sonnet 4.6 fallback), extracts fields
- `handleScanFiles(files, p)` — queues multiple files for batch scanning on property p
- `runScan(p)` — scans all queued files for property p, bulk-adds as expenses
- Every property expenses tab has an AI Receipt Scanner panel (tap to take/upload, select multiple, Scan All & Add)
- Category suggestion uses `claude-haiku-4-5-20251001`

---

## Data Structures

### Expense object
```js
{ a: "150.00", d: "Paint supplies", c: "Materials & Supplies", v: "Home Depot",
  dt: "2026-04-15", receipt: "https://...", w9: false, credit: false,
  recur: "monthly", recurId: "r…" }   // recur/recurId only on recurring entries
```

### Mileage trip
```js
{ id: 1234567890, miles: 12.5, purpose: "Site visit", date: "2026-04-10", dateEnd: "2026-06-01", prop: "bradford" }
```

### Property data (propData[key])
```js
{ addr: "19311 Bradford Court", city: "Strongsville", state: "Ohio", zip: "44149",
  purchase: 85000, sold: 0, pdate: "2026-01-15", sdate: "", offer: "2026-01-10",
  status: "Renovation", notes: "", budget: 50000 }
```

### Balance sheet (propData._bs)
```js
{ cash: 5000, loans: 120000, payable: 2500 }
```

---

## What Has Been Fixed (session history)

- `changePin()` — n/c/e were undefined
- `updateBudget()` — pct was undefined
- `setROIItem()` — lbl was undefined inside forEach
- Tax CSV — broken template literal for mileage rate, hardcoded filename, mileage not deducted from net profit
- Tax PDF — same math + richer layout with Schedule C lines, per-property table, contractors
- On-screen Tax Summary — mileage now deducted from net profit and SE tax
- Missing DOM elements: `ep-photo-wrap`, `ep-photo-inp`, `apikey-btn`, `co-ein-display`
- W-9 contractors filter — was showing all Labor/Contractor >= $600 regardless of checkbox
- Balance sheet — inputs were ignored, equity never subtracted liabilities
- Mileage tracker — was showing all years, now filters by taxYear
- Balance sheet header — was hardcoded "2026", now uses taxYear variable
- Button styles — Add Expense (solid red `#c0392b`), Credit/Refund and Add Income (solid green `#1a7a4a`), all with white text
- Hardcoded property pages removed — Bradford, Boston, Warblers now use `buildPropPage` like all other properties
- `buildPropPage` updated to accept `force` param; `saveEditProp` passes `true` so address header updates on edit
- Multi-receipt AI scanner added to every property's Expenses tab (was previously only on general expenses)
- CSV bulk import added: Import CSV button on every property and general expenses tab
- Closing Statement AI import tab added (between Expenses and Docs) — works for buyer and seller statements
- Credits split into own tab per property; credits excluded from Expenses tab totals; `renderCr()` added
- Dashboard stats replaced with Net Profit, All-In Cost, Avg ROI (3 cards)
- Glass morphism UI applied site-wide (backdrop-filter, rgba backgrounds)
- Background image: `Gemini_Generated_Image_d4zq21d4zq21d4zq.png` in repo root, served via raw.githubusercontent.com
- Hourly cloud snapshots: `saveHourlyBackup()` / `restoreCloudBackup()` on Company tab, max 7 kept
- Supabase Auth + RLS implemented: login screen, session tokens on all requests, `sbLogin`/`sbRefreshAuth`/`sbLogout`; Cloud Account card on Company tab
- `esc(s)` HTML escape helper added, used throughout `renderE`, `renderCr`, `renderEFiltered`, `showVendorSuggest`
- `_pushPending` flag prevents autoSyncPull from overwriting a pending save
- `fmt(n)` handles NaN — returns `$0.00` instead of crashing
- Property detail page: photo removed from info view; only info card shown. Photo edit/delete moved into Edit Property modal
- Edit Property modal scroll fixed for iPhone: `max-height:88dvh` + `touch-action:pan-y`
- Date inputs on mobile no longer overflow: `width:100%;min-width:0;box-sizing:border-box` on `.fg input`
- Docs tab Add Document button always rendered by `renderDocs()`; accepts multi-file and multi-page docs
- Doc upload rewritten: `handleDocFiles()` + `saveDocFile()` — saves to `propData._docs[p]`, then uploads to Supabase storage; no longer routes to receipt scanner queue
- `buildPropPage()` Expenses tab includes AI Receipt Scanner panel and CSV Import button for all properties
- Dashboard mini-cards grid uses `align-items:start` — prevents CSS stretch making adjacent card appear to open when one is toggled
- Expenses tab total shows **gross expenses only** (not net of credits); `expGross` computed separately from `eTotal()` in `refreshSite()`
- "Meals (50% deductible)" expense category added; IRS 50% limit applied in `exportTaxPDF()` (Line 24b), `exportTaxCSV()`, and `refreshSite()` net profit calculation
- Date inputs in `openAddExp()` and `openAddCr()` use `toLocaleDateString('en-CA')` (not `toISOString()`) to avoid next-day UTC timezone bug
- Dashboard "Tax Exempt" tab renamed to "Tx Ex/Cps"
- Estimates tab added to every property page — `propData._estimates[key]` array; functions: `getEstimates`, `openAddEst`, `openEditEst`, `saveEst`, `delEst`, `renderEstimates`
- Viewport meta: `maximum-scale=1.0` was removed (no longer needed); iOS auto-zoom prevented by `font-size:16px` on all modal inputs instead
- Recurring expenses: checkbox + frequency (Weekly/Monthly/Quarterly/Yearly) in Add Expense modal; `_recurDates(startDt,freq)` generates all instances from start date through today; each entry tagged with `recur: freq` field; shown with purple `↻ freq` badge in expense list; available on all properties and general expenses
- Multi-page receipt support: PDF receipts converted to per-page images via PDF.js; `pdfToImages()` renders all pages; receipt field supports string or array; `_receiptThumb()` shows page count badge; lightbox has prev/next nav (`lbNav`)
- Receipt delete: `deleteEditExpReceipt()` / `deleteEditCrReceipt()` in edit modals; sets `__deleted__` sentinel, cleared on save
- `_uploadBlob(blob,path,contentType)` — direct blob upload to Supabase storage
- `_stripB64Receipts(ex)` — strips base64 from expense receipts before localStorage/cloud save; keeps only http URLs
- `_receiptArr(r)` — normalizes receipt field (string|array|null) to array
- `autoSyncPull` extra merge uses `_mergeReceipts()` to preserve local receipt images
- `saveHourlyBackup` strips base64 receipts from backup payload
- `netProfitAfterMileage` uses `netProfitFull` directly (no falsy fallback to undefined `netProfit`)
- Task rendering (`renderDashTasks`, `renderTasks`, `renderPropTasks`) escapes title and property with `esc()`
- `renderPropTasks` matches tasks by key OR address (task dropdown saves address string, not key)
- Documents panel close button added (`toggleDashDocs()`)
- Trash / recycle bin system: `getTrash()`, `trashItem()`, `restoreTrashItem()`, `deleteTrashItem()`, `emptyTrash()`, `renderTrash()` — deleted items kept 30 days in `propData._trash`; all delete functions (expenses, credits, tasks, mileage, estimates, docs) route through trash; `purgeOldTrash()` runs on startup; Recently Deleted section on Company tab
- AI receipt scanner date fix: if no transaction date found returns null; app defaults to today (`toLocaleDateString('en-CA')`); prompt explicitly excludes copyright/footer years
- Lightbox `#m-lbox` z-index raised to 9000 — was appearing behind expense modals on mobile
- Contractor payments expandable dropdown: "Show all X payments" button on each contractor card using `data-cid` / `data-cnt` attributes
- XSS: `esc()` applied to all innerHTML render paths — `buildPropPage`, `renderPropCards`, `renderPots`, `renderDashPots`, `renderIncome`, `renderCalDay`, `renderContractors`, bank accounts, `ohioAutocomplete`, closing statement fields, docs tab
- `anthropicKey` removed from Supabase cloud payload in `save()` — API credentials must never be stored in application data
- `propImgs` added to `exportBackup()` — was silently missing, causing photo loss on local backup restore
- Calendar defaults: `calM` and `calS` now initialize to `new Date()` instead of hardcoded May 2026
- `openAddIncome()` date bug fixed: uses `toLocaleDateString('en-CA')` instead of `toISOString()` (UTC timezone bug)
- `var extra` in calendar rendering renamed to `var extraCount` — was shadowing global `extra` expense object
- `startAutoSync()` has `clearInterval` guard (`let _syncTimer`) — prevents interval stacking on re-call
- `autoSyncPull` catch block now logs: `catch(e){ console.warn('autoSyncPull error:',e); }` — was silently swallowed
- Global `unhandledrejection` handler added for visibility into mobile crashes
- `suggestExpCategory` XSS fix: AI-returned category text stored in `window._catSuggestions[key]` object, referenced by key in onclick — no user-controlled text interpolated into JS strings
- `runIncomeScan` fixed: income receipts uploaded to Supabase storage (URL saved), not stored as base64 blobs in cloud payload
- Duplicate expense/credit check now matches on amount + date + description (was amount only — false positives on different-date same-amount expenses)
- All 24 native `confirm()` dialogs replaced with `appConfirm(msg, okLabel)` — returns a Promise, all callers converted to `async`/`await`; custom modal matches app glass morphism style; native confirm is blocked in some mobile WebViews
- `tests.html` added — 22 financial calculation assertions covering `fmt()`, `eTotal()`, `propNetProfit()`, `propROI()`, `mileageDeduction()`, `mealsCorrection()`, `netProfitAfterMileage()`; open in browser to run
- `.github/workflows/pages.yml` added — custom GitHub Pages workflow with 3-attempt retry logic (15s, 30s delays) for flaky GitHub Pages deploy API; `concurrency: group: pages` prevents overlapping deploys
- `refreshSite(scope)` scoped: added `scope='stats'` param that skips 8 expensive DOM renders (renderPropCards, renderE general, renderIncome, renderDashPots, renderDashTasks, renderDocCards, loadNotes, loadBalanceSheetInputs); all hot-path callers (expense/credit/task/income/pot add/edit/delete, receipt scan, CSV import, closing import, trash restore) use 'stats'; full refresh kept for startup, tab switches, year changes, autoSyncPull
- BEXP hardcoded expense data fully migrated: all entries confirmed in Supabase, `BEXP` const deleted from `index.html`, `allE()` simplified to `return extra[p]||[]`, migration function and all `_migrated` guards removed; one missing warblers entry ($15,629.56) was added via console before deletion
- Paste receipt support added to credit modals (`#m-credit`, `#m-edit-credit`) via `handleCrPaste()`; registered on `openAddCr`/`openEditCrByIndex`, removed in `closeModal`
- Estimates modal AI scan: drop zone + `handleEstImage()`/`handleEstDrop()`/`handleEstPaste()`/`scanEstImage()` — AI fills all estimate fields from a pasted/dropped image
- Duplicate expense check: matches amount + date only (description comparison removed per user request — amount+date is the intended behavior)
- Return Item feature in Edit Expense modal: hidden form (`id="eeexp-return-form"`) revealed by `toggleReturnForm()`; `saveReturnCredit()` stamps `_rid` on both original expense and new credit; `renderE()` shows RETURNED (red) / PARTIAL RETURN (amber) badges based on linked `_rid` credits
- `#m-confirm` dialog: `align-items:center !important; justify-content:center !important` — stays centered on screen instead of top
- Mileage form redesigned: property first (auto-fills start date from `pdate||offer`, end date from `sdate||today`, purpose from address); `onMilePropChange()` handles auto-fill; `window._editMileageId` flag for stable edit mode; `openEditMileage(id)`, `cancelMileageEdit()`, `_resetMileageBtn()` added; no bulk-add button
- Mileage year filter: checks both `t.date` (start) and `t.dateEnd` — fixed in `refreshSite`, `exportTaxPDF`, `exportTaxCSV`, `renderMileage` (superseded 2026-11-27: start date only, to stop double-counting)
- Tax calculation audit (first pass): `refreshSite` now passes `taxYear` to `propSold`, `eTotal`, `propPurchase`; `mealsAll` filter includes `taxYear`; `soldProps` filter uses `propSold(p,taxYear)>0`; P&L rows use year-filtered values; `netProfitAfterMileage = netProfitFull - mileDeduction + mealsAll*0.5`; `tax-revenue` uses `totalRevIncome` (includes other income); PDF/CSV export both include `otherIncome` in total revenue; `propSold(p,yr)` returns 0 when `sdate` empty and `yr` specified
- Tax calculation audit (second pass — deep logic): fixed 9 bugs:
  1. `setEl("bs-prop-val")` removed — no such element exists (was silent no-op)
  2. `pl-total-rev` now uses `totalRevIncome` (was `revenue` — omitted other income, table didn't add up)
  3. `stat-net-profit` now subtracts `mileDeduction` (was overstating dashboard net profit by full mileage amount)
  4. `stat-avg-roi` filter now uses `propSold(p,taxYear)` (was unfiltered — included sold properties from all years)
  5. `delEst` trash label uses `item.job||item.contractor||'Estimate'` (was `item.desc` — field doesn't exist on estimate objects)
  6. `deleteIncome` now routes through `trashItem` before filtering (was permanently deleting without 30-day recovery)
  7. `_recurDates` month-end overflow fixed: day clamped to `Math.min(day, new Date(y,m+2,0).getDate())` for monthly/quarterly/yearly — prevents Jan-31 drifting to Mar-3
  8. Closing statement import fallback date uses `toLocaleDateString('en-CA')` (was `toISOString()` — UTC off-by-one after 8pm local)
  9. `propNetProfit` now adds back `meals*0.5` (was over-deducting meals; per-property and portfolio figures now consistent)
- Contractor delete fixed: `deleteContractor` now clears `w9=false` on all matching expenses (was only removing `propData._contractors` entry — auto-detected contractors kept reappearing); `deleteContractorByIdx` made async; `openAddContractor` replaced native `prompt()` with modal
- CSV import: preview confirm before importing ("Import 722 expenses totaling $X?"), duplicate check (amount+date), `importExpCSV` made async
- W9 checkbox: `hookW9Listeners` guarded with `_done` flag to prevent listener stacking on every modal open; `scanExpReceipt` now calls `checkW9Visibility('exp')` after AI fills fields
- Receipt upload failure: `_receiptUploadFailed` flag set on failed Supabase storage uploads; prominent red error shown; `saveExp` blocked until receipt is removed or re-attached on better connection
- Retry Failed Receipts button on Company tab: scans all expenses in memory for base64 receipts, uploads to Supabase storage, updates records so other devices sync
- Scan date `"null"` bug fixed: AI returns string `"null"` (not JSON null) when no date found; `"null"` is truthy so fallback to today never triggered; fixed on both expense and credit scan paths
- Fixed Assets tab added to Tax page: `propData._assets` array; Section 179 / Bonus Depreciation / MACRS 5-yr elections; vehicle fields (make/model/year/VIN/GVWR/miles); IRS caps enforced (passenger car $12,200, heavy SUV $28,900, truck/equipment no cap); loan interest tracked separately (Schedule C Line 16); deductions flow into `refreshSite` net profit, P&L, Tax Summary, exportTaxPDF, exportTaxCSV; functions: `getAssets`, `assetDeduction`, `totalAssetDeductions`, `totalAssetInterest`, `renderAssets`, `openAddAsset`, `openEditAsset`, `saveAsset`, `deleteAsset`, `toggleAssetTypeFields`, `toggleAssetElectionFields`, `updateAssetCalc`
- `syncAllReceiptsToCloud` forEach body was empty — filled with base64 receipt scan logic
- `exportTaxPDF` popup null check added: alerts user if pop-up is blocked and returns early
- `propPurchase` year filter: was checking `pr.sdate` (sale date) instead of `pr.pdate` (purchase date) — fixed
- `scanOne` JSON guard added: uses regex match for `{...}` block instead of direct `JSON.parse` on raw text
- `downloadDoc` now uses `doc.url||doc.data` — supports both old data-URL and new Supabase URL storage paths
- `saveDocFile` catch block now sets `doc._pending=true` and calls `save()` on upload failure
- `runIncomeScan` wrapped in try/finally — button re-enabled even on error; also validates file is an image before API call (FIX 17)
- `exportTaxPDF` XSS: added local `he()` helper; wrapped `pr.addr`, `cat`, `c.vendor`, `c.ein`, `a.description`, `a.type` in HTML escaping
- `renderContractors` manual-only section: wrapped `c.name`, `c.ein`, `c.phone`, `c.email` with `esc()`
- `ohioAutocomplete` debounced with 350ms `window._ohioTimer`; fetch wrapped in try/catch
- `pl-stat-net` stat card now updated after `plNet` is computed (fully adjusted for mileage, assets, meals)
- `taxYear` default changed from hardcoded `2026` to `new Date().getFullYear()`
- `renderTaxYearBtns` start year is 2026 (business started 2026; 2024/2025 buttons removed 2026-12-22)
- Financing tab added to every property page: `propData._loans[key]` array stores loan objects (type, lender, amount, rate %, startDate, endDate, interestOnly, notes); `getLoans(p)`, `totalActiveLoans()` helpers; `openAddLoan/openEditLoan/saveLoan/deleteLoan/renderLoans/logLoanPayment` manage the shared `#m-loan` modal; each active loan card shows a green **+ Log Payment** button (`logLoanPayment`) that opens the Add Expense modal pre-filled with today's date, calculated monthly interest, and category "Financing / Interest" (Schedule C Line 16) — user adjusts actual amount before saving; balance sheet auto-detects total from `totalActiveLoans()`
- Return badges (RETURNED/PARTIAL RETURN) clipped on mobile — description text now in its own `<span>` with ellipsis; badges render in a wrapping flex row below so they're always visible on narrow screens
- `changePin()` skips current-PIN check when no PIN stored in localStorage (first device setup)
- PIN screen: keyboard input on desktop — `keydown` listener feeds 0–9 and Backspace into `pinKey`/`pinDel`; registered once via `window._pinKeyHandler` guard
- PIN screen: `touch-action:manipulation` on screen container and `.pin-key` buttons prevents double-tap zoom on mobile
- Forced PIN-change prompt removed — first-use auto-unlock path deleted; `getPin()` falls back to default `'0828'`; wrong guess when no PIN saved shows hint "No PIN saved on this device — try 0828 (default)"
- Lightbox close button uses `env(safe-area-inset-top/right)` so it clears the notch/Dynamic Island on iPhone
- Lightbox pinch-to-zoom: `_initLbPinch()` adds touch handlers for pinch scale (1–8×) zooming toward the finger midpoint (focal point computed at touchstart); double-tap resets; zoom resets on page nav
- Auth re-login UX: `apex_last_email` saved on successful login; `initAuth` pre-fills email and auto-focuses password field on re-login; network errors during token refresh no longer clear the session
- `_recurDates` 500-cap: logs `console.warn` when hit; `saveExp` shows user-visible error and blocks save if cap reached
- `restoreBackup` FileReader wrapped in Promise — async function now properly awaits file reading
- `checkPin` first-use flow: if no PIN stored in localStorage, auto-unlocks and prompts user to set a PIN; also clears `pinEntry` after successful unlock
- `startAutoSync` `visibilitychange` listener: removes old handler before adding new one via `window._visHandler` guard
- `saveHourlyBackup` skips automatic snapshots if last backup was < 55 minutes ago (uses `propData._backups` timestamps)
- `appConfirm` keyboard-accessible: Escape key cancels; `#m-confirm` element has `role="dialog" aria-modal="true"`
- `renderQ` and `handleIncomeScanFiles`: `f.name` wrapped with `esc()` in innerHTML
- Duplicate `expReceiptMime` declaration removed (kept the one in expenses section at line ~3084, removed from top-of-script var declarations)
- Frequent re-login on phone fixed: `sbRefreshAuth` no longer wipes session on `invalid_grant`; instead shows a password-only re-auth overlay (`#m-reauth`) so app state is preserved and user re-enters password without a full page reload; `_reauthPending` flag blocks further refresh attempts while modal is open; `doReauth()` calls `sbLogin` then hides modal and kicks `autoSyncPull`
- Property photo upload fixed: `_uploadBlob()` now routes through `sbFetch()` (auto-retries on 401) instead of raw `fetch()`; base64 silent fallback removed; upload failures now show a visible red error with retry prompt
- Property page tabs (mobile): 8 tabs display as a 4-column × 2-row CSS Grid on mobile via `.prop-tab-bar` class; `buildPropPage()` adds the class to the tab bar div; CSS in `@media(max-width:…)` block: `grid-template-columns:repeat(4,1fr)`
- Batch receipt scan date default fixed: `runScan` path now checks `r.data.date && r.data.date !== 'null'` before using AI date (was using plain `||` which treated string `"null"` as truthy, skipping today fallback)
- Doc open on mobile fixed: Supabase-hosted PDFs now render as a direct `<a href target="_blank">` anchor instead of a JS-simulated `.click()` — eliminates iOS Safari throttling delay; non-PDF non-image Supabase docs also get an open button (previously had none)
- Equipment / Truck Rental expense category added to all 4 category dropdowns (exp-cat, eeexp-cat, cr-cat, eecr-cat) and AI suggestion string
- Cellular sync optimization: `_syncInterval()` returns 15000ms on 2G/3G/slow-2g (via `navigator.connection.effectiveType`), 5000ms otherwise; `startAutoSync` and visibility handler use `_syncInterval()`
- Property photo upload fixed (again): `handlePropImg` now uses `processReceiptImage(file, false)` — no receipt auto-crop on house photos; uploads via `_uploadBlob` directly
- `syncAllReceiptsToCloud` fixed: for loop destructured `{p,i,e}` but toUpload stores `{p,i,r,ri}` — `e` was always `undefined`, causing TypeError on every "Retry Failed Receipts" call; now destructures `{p,i,r}` and updates `extra[p][i].receipt` directly, preserving multi-receipt arrays via `_receiptArr`
- Warranty Receipt feature: checkbox on Add/Edit Expense modals (`exp-warranty`, `eeexp-warranty`); stored as `e.warranty=true`; WARRANTY badge shown in expense list; `renderWarrantySection(p,el)` renders buyer warranty packet in Docs tab; `exportWarrantyPDF(p)` uses jsPDF + html2canvas to generate a real PDF (letter size, JPEG compressed at 0.75 quality, scale 1.5); downloads as `Warranty-Receipts-{addr}.pdf`; iOS uses Web Share API (`navigator.share({files})`) for native share sheet
- Credits tab re-renders on open: Credits tab button onclick calls `renderCr('${key}')` directly so credits always show when tab is tapped
- `saveEditProp` blank page fix: calls `showProp(p)` after `buildPropPage(p,true)` so rebuilt page gets `.active` class restored
- `propPurchase` COGS fix: checks `pr.sdate` (sale date) for year filter — acquisition cost deducted in year of sale, not year of purchase; a prior "fix" in history had it wrong (reversed back to correct behavior)
- Dashboard net profit formula changed to realized profit: only sold properties' revenue/expenses count; active property renovation costs excluded (they haven't generated revenue yet); Tax page keeps full Schedule C math unchanged
- Dashboard meals correction: `soldMeals` used (sold props + general only) instead of all-property meals, so meals add-back matches what was actually subtracted in sold property expenses
- Hourly backup throttle fixed: `saveHourlyBackup` now records timestamp to `propData._backups` after each snapshot; previously nothing was written so a new snapshot was created on every page load
- Recurring expenses auto-extend: `extendRecurringExpenses()` runs on startup; scans all expenses with `recur` field, finds latest date per group (matched by amount+description+category+vendor+frequency), generates any missing periods from there through today, saves silently
- Mileage trip edit fix: `openEditMileage` no longer calls `populateTaskPropDropdown` (which destroyed the key-based `mi-prop` dropdown); now just sets `.value` directly on the pre-populated dropdown
- Restore Backup now restores `propImgs`: `restoreBackup` was not restoring property photos even though `exportBackup` included them
- Edit Task property dropdown fix: task modal now consistently uses `populateTaskPropDropdown` (address-valued options) in both add and edit paths; was previously mixing keys and addresses causing wrong property to show on edit
- Closing Statement tab: **Clear / Cancel button** added (`clearClosingUpload(key)`) — grey ✕ Clear button appears as soon as a file is picked; resets status, preview, file input, and `window._closingData[key]`; hidden until a file is uploaded
- Closing statement import: sale/purchase price no longer imported as a credit expense — AI prompt strengthened to exclude Sale Price from credits array; safety filter in `importClosingStatement` skips any credit entry whose amount matches `transactionPrice` (within $1)
- Dashboard property cards sorted by purchase date descending (newest first); properties with no `pdate` sort to top (treated as most recent); `renderPropCards` applies sort before filter
- Version string bumped to `v2026-11-26-A` (now `v2026-12-22-C`) in HTML comment and `initPin` console log to bust browser cache
- **IRS rate constants extracted**: `IRS_SE_TAX_RATE = 0.1413`, `IRS_CAP_PASSENGER_CAR = 12200`, `IRS_CAP_HEAVY_SUV = 28900` — defined near top of script; all 3 uses of `0.1413` and both asset cap magic numbers replaced with constants; update each January
- Bonus depreciation label corrected: was "60% in 2024, 40% in 2025" (stale); now "40% in 2025, 20% in 2026"; default bonus % changed from 60 → 20 in `openAddAsset`, `openEditAsset`, `saveAsset`, `assetDeduction`, and `updateAssetCalc`
- **Software / Subscriptions** added to credit dropdowns (`cr-cat`, `eecr-cat`) — was in expense dropdowns but missing from credit dropdowns, blocking software refund recording
- Branch/main divergence fixed: all session fixes merged into `main` (feature branch was ahead by 7 commits; GitHub Pages was serving old code). **That merge (2a4f3c2) overwrote main's index.html and silently dropped 3 fixes** (backup throttle, restoreBackup photos, task dropdown) — all re-applied in the 2026-11-27 audit. Lesson: never resolve a merge by checking out one side's whole file.
- **2026-11-27 multi-pass audit** (sync, financial math, security, UI, performance) — fixes:
  - Re-applied the 3 fixes lost in the bad merge (above)
  - `restoreBackup` now pushes to Supabase synchronously before reloading (debounced `save()` was cancelled by the reload, so restores were silently undone) and restores `propImgs`/`propData._mileage`
  - `autoSyncPull`: re-checks `_pushPending` after the fetch resolves (edit made mid-fetch was reverted); refreshes `window._mileage` from cloud; strips base64 before writing localStorage
  - Startup mileage: cloud `propData._mileage` always wins when non-empty (stale second device used to overwrite other device's trips)
  - Mileage year filter now uses the trip START date only (`date`, falling back to `dateEnd` if no start) — trips spanning two years were deducted in both
  - 1099 contractor totals in PDF/CSV now filtered by `taxYear` (were all-years)
  - Dashboard realized profit: sold properties' expenses counted across ALL years (`eTotal(p)`), not just the tax year; sold-property meals add-back likewise; general expenses stay year-filtered
  - P&L: mileage row no longer shows ($0.00) when only meals exist; meals add-back shown as `+$X`
  - Input validation: amount must be > 0 and date required in `saveExp`, `saveEditExp`, `saveCr`, `saveEditCr`; `addMileage` requires miles > 0, purpose, start date (shows alert instead of silently returning)
  - CSV import: amounts taken as absolute value (bank exports show debits negative / in parentheses); `MM/DD/YYYY` and `MM-DD-YY` dates normalized to `YYYY-MM-DD`; rows with unreadable dates skipped and counted
  - Closing statement import skips line items with non-numeric/zero amounts (was storing "NaN"); settlement date and error text escaped
  - Recurring series identity: new series get `recurId`; `extendRecurringExpenses` groups by `recurId` (fallback `description|category|freq` for old data) and extends from the latest entry's amount/vendor — editing one month no longer forks a duplicate series
  - `pdfToImage`/`pdfToImages`: `pdf.destroy()` + `revokeObjectURL` in `finally` (PDF.js memory leak)
  - `scanEstImage`/`scanCrReceipt`/income scan: extract `{...}` with regex before `JSON.parse` (stray AI text caused raw "Unexpected token" errors)
  - `checkPin` catch no longer hides the PIN screen on error — shows "PIN check failed"
  - XSS: `esc()` on backup/snapshot error messages, task-dropdown addresses, balance-sheet and P&L property addresses
  - Hourly backup failures logged to console; localStorage-full fallback logged instead of swallowed
  - Verified: both script blocks parse; headless Chromium load has no script errors; dashboard net profit, mileage year filter, card sort, and recurring extend checked against hand-calculated values

- **AI scan JSON parse fix (2026-12-03)**: `_parseAIJSON(text)` helper pulls the first complete `{...}` object out of AI replies (string-aware brace matching). The old greedy `/\{[\s\S]*\}/` regex grabbed from the first `{` to the LAST `}`, so a reply with a second object or a note after the JSON failed with "Unexpected non-whitespace character after JSON". Used by `scanExpReceipt`, `scanOne`, `scanCrReceipt`, `scanEstImage`, income scan, closing statement import. Version `v2026-12-03-A`

- **Smartest AI model for scans (2026-12-03)**: all Anthropic calls go through `_aiFetch(url,opts)`. It tries `AI_MODELS` in order (`claude-fable-5-2` → `claude-opus-5-5`), then the call's original model (`claude-sonnet-4-6`), on any HTTP error, refusal, or empty reply. It raises `max_tokens` to 16000 for reasoning and flattens the reply to a single text block, so `content[0].text` callers keep working. Haiku category hints pass straight through. The console logs `AI scan model:` with the model used. Version `v2026-12-03-B`

- **Leaked Anthropic key removed (2026-12-15)**: Anthropic disabled the hardcoded key (`sk-ant-api03-fxg…_AAA`) as exposed. Hardcoded fallback deleted from `getApiKey()`; stored copies of the revoked key auto-cleared; `_aiFetch` shows a clear message when no key is set or the key is rejected (401). User must create a new key in Console and paste it on each device. Note: the old key remains in git history but is dead. Version `v2026-12-15-A`

- **AI key setup on phone + desktop (2026-12-15)**: header `⚡ Set AI Key` button (`#api-key-btn`) now shows whenever the device has no key (`updateApiKeyBtn` runs at startup) and hides once saved; Company tab status no longer says "Using built-in key". Verified in headless Chromium at iPhone 13 and 1366px desktop: revoked key auto-cleared, button visible, scan shows the no-key message, saving a key works and hides the button, no script errors. Note: `IS_CLAUDE_AI` is true on `file://` and `localhost`, so test over `127.0.0.1`. Version `v2026-12-15-B`

- **Auto-update for stale phone cache (2026-12-15)**: iPhone kept serving old code. `_checkForUpdate()` fetches the page with `cache:'no-store'` 3s after load and whenever the app returns to view; if the `<!-- APEX vX -->` comment differs from `APP_VERSION`, it reloads once (guarded by sessionStorage `apex_upd`). **When bumping the version, change the HTML comment, `initPin` log AND `APP_VERSION` together.** Version `v2026-12-15-C`

- **Cloud no longer restores an AI key (2026-12-15)**: `loadData` used to copy `anthropicKey` from old cloud data into localStorage when a device had none, which could put an old key back on a phone. Removed. Version `v2026-12-15-D`

- **Tax year buttons never showed (2026-12-22)**: `renderTaxYearBtns()` was defined but never called at startup, so the Tax page had no year picker and every view was stuck on the current year (a mileage trip starting in 2025 looked missing). Now called in `loadData().then()`. Also `setTaxYear` now calls `renderMileage()` — the trip list wasn't redrawn on year change, so 2026 trips showed under 2025. Version `v2026-12-22-B`

- **Flip rehab costs capitalized (2026-12-19)**: Tax page, P&L, PDF and CSV deducted rehab on unsold flips in the year paid. Now rehab categories move to the sale year with the purchase price (inventory / COGS); carrying costs and overhead stay deducted when paid (small-business §263A exemption). Ending inventory line now shows purchase + rehab on unsold flips. Note: this also changes figures for past tax years already filed. Dashboard unchanged. Version `v2026-12-19-A`

- **AI key syncs with the account (2026-12-18)**: user kept re-entering the key on iPhone because iOS deletes site storage (the hardcoded fallback used to hide this). The key is now saved to Supabase row `id='secrets'` (RLS: authenticated only; not matched by the `backup-*` listing, not in `main`). Saving or clearing on any device pushes it; `pullApiKeyFromCloud()` runs at startup and when the app returns to view, only if the device has no key. Verified in headless Chromium (iPhone 13): key pulled from cloud, save pushes to `secrets`, `propData` holds no key, no script errors. Version `v2026-12-18-A`

---

## Developer Rules (Ongoing)

- **Keep CLAUDE.md current** — after every fix, feature, or structural change, update the relevant section (fix history, function reference, audit scores). Do this automatically without being asked.
- **Update audit scores** after completing items that address a listed gap — recalculate and update the table.

---

## Audit Scores (last assessed 2026-11-27)
| Area | Score | Main remaining gap |
|---|---|---|
| Security | 64/100 | AI key is readable by the signed-in browser (localStorage + `secrets` row); a server-side proxy would keep it off devices entirely |
| Performance | 74/100 | `refreshSite()` still rebuilds full DOM on tab switches and year changes |
| Reliability | 86/100 | Offline-start then edit can still push a stale local copy over newer cloud data (needs a merge strategy) |
| Data Integrity | 90/100 | Whole-document last-write-wins sync: two devices editing within ~5s can drop each other's change |
| Maintainability | 36/100 | Single ~6700-line file, no module system |
| Testing | — | `tests.html` tests its own copies of the functions, not index.html — gives no real coverage |
| **Overall** | **72/100** | |

---

## Backup
Company tab → Export Backup → save JSON file to iCloud/Google Drive weekly.
Restore: Company tab → Restore Backup → select the JSON file.
