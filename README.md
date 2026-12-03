# Expense Tracker Plus

A private, offline-first expense tracker for Android, in **English, French and Arabic**, with
**six currencies** and live exchange rates. No account, no ads, no tracking: your expenses stay
on your phone.

**[Download version 2.3.2 (Android 7.0 or newer)](https://github.com/John318-glitch/expense-tracker-plus-app/releases/tag/v2.3.2)**
· **[All versions](https://github.com/John318-glitch/expense-tracker-plus-app/releases)**
· **[What's new](#whats-new-in-each-version)** · **[Privacy policy](PRIVACY.md)**

| | |
|---|---|
| ![Overview, English (wide layout)](screenshots/pc-dashboard-english.jpg) | ![Overview, Arabic (phone layout)](screenshots/phone-dashboard-arabic.jpg) |
| ![Currency converter, French (phone layout)](screenshots/phone-converter-french.jpg) | ![Overview, Arabic (wide layout)](screenshots/pc-dashboard-arabic.jpg) |

*Screenshots from version 2.1 with sample data. Versions 2.2 to 2.3.2 add the features below;
2.3 has a new look ("Cedar and tiles"), 2.3.1 lets you choose between three looks, and 2.3.2
starts new installs in the Classic look.*

## App details

| | |
|---|---|
| App name | Expense Tracker Plus |
| Package name | `com.cmps445.expensetracker` |
| Current version | 2.3.2 (version code 232) |
| Android | 7.0 or newer (API 24), phones and tablets |
| Permissions | **Internet** (to download exchange rates) and **fingerprint** (only used if you turn on the optional app lock) |
| Signing certificate (SHA-256) | `5e8af70dc04decc0376493e956c9291e07a21232decec29891253697d2e4cb6a` |
| Languages | English, French, Arabic (full right-to-left layout) |
| Currencies | US Dollar, Lebanese Pound, Euro, Saudi Riyal, UAE Dirham, Egyptian Pound |
| Price | Free, no ads, no in-app purchases |
| Data | Stored only on the device; nothing is collected or shared ([privacy policy](PRIVACY.md)) |

## Features

* **Income and balance:** add salaries, gifts and refunds; each month shows income, spending,
  the balance and how much of your income you kept.
* **Bills and subscriptions:** rent, phone plans and subscriptions with their next due date and
  how often they come back; *Paid* logs the expense and moves the bill on. A *Due soon* card
  shows what is late or due within 7 days (no notifications: nothing runs in the background).
* **Smart insights** on the overview: where the month is heading, categories that went up or
  down, the biggest expense, days without spending. Worked out on the phone from your own data.
* **App lock (optional):** a PIN of 4 to 6 digits, and your fingerprint on Android 9 or newer.
  While the lock is on, screenshots and screen recording of the app are blocked.
* **Quick add that learns:** an expense you log 3 times gets its own one-tap button, with Undo.
  Pin or hide buttons; regular payments (rent, a phone bill) are marked when they are due.
* **Budgets:** a monthly budget plus optional limits per category; bars turn orange at 75% and red
  at 90%, with a warning when a limit is near or passed.
* **Your own categories** next to the built-in ones, each with its own filter, colour and budget,
  and a ready-made icon picked from its name (Gym, Rent, Coffee...).
* **One currency for the whole app:** pick a currency anywhere and every total, chart and the
  converter switch to it. Each expense keeps the amount and currency it was entered in.
* **Live exchange rates** while the app is open, checked before use; works offline with the last
  good rates.
* **Reports:** monthly totals, the last 6 months as columns or as a trend (trend line, average,
  estimate for next month), spending per category and a month calendar.
* **Cashflow page:** your current balance, income and expense totals that switch the list, search,
  a sort menu and a filter by category, dates (last 7 or 30 days, this or last month, last 3
  months, this year) and amount.
* **Import from another expense app:** pick its CSV or Excel (.xlsx) export; you see a preview
  before anything is added, records already in the app are skipped, and Undo takes it back.
* **Backup and restore:** one backup file with your records, budgets, bills and settings, saved
  where you choose; restore it on the same or a new phone, with Undo.
* **Three looks** (Classic, Cedar, Notebook), each light and dark, CSV export, a guided tour, and a
  "what's new" tour after each update.

## What's new in each version

Every version stays available on the [releases page](https://github.com/John318-glitch/expense-tracker-plus-app/releases).
Installing a newer version over an older one keeps your data.

### 2.3.2 (December 2026)

* **Import from another expense app:** its CSV or Excel (.xlsx) export, picked with Android's own
  file picker. A preview shows how the columns are read before anything is added; records
  already in the app are left out, and Import has Undo.
* **Backup and restore:** *Save backup* writes one file with your expenses, income, budgets,
  bills and look / language / currency settings (never your PIN or app-lock data) to a place you
  choose with Android's own Save dialog. *Restore a backup* checks the file first, asks before
  replacing anything, and offers Undo.
* **Export to CSV** now also uses Android's Save dialog, so the file goes where you choose.
* **Filter by dates and amount** on the Cashflow page, next to the category filter.
* New installs start in the **Classic** look; an installed app keeps the look you chose.
* **Fix:** on some phones (seen on a Samsung), the app could stop with "Could not open file ...
  (not found)" after Android cleaned up its cache. The app is now read straight from the APK.
* No new permissions: the file picker and the Save dialog are Android's own and give the app
  only the one file you pick, once. Installs over 2.3.1 and keeps your data.

### 2.3.1 (December 2026)

* **Three looks** to choose from in Settings: Cedar, Classic (the violet look of 2.2) and
  Notebook (a paper ledger with a typewriter font), each in light and dark.
* **Cashflow page** (was Expenses): the current balance at the top, Income and Expenses cards
  that switch the list, and a sort menu and a category filter next to the search. Its sizes
  follow the screen, from small phones to tablets.
* **Trend view** in Reports for the last 6 months, with the direction and an estimate for next
  month.
* **Icons for your own categories**, chosen from the name (in English, French or Arabic).
* A text cursor you can move, a calendar spanning 10 years either way, smoother shapes, pop-ups
  that fade out, budget colours at 75% and 90%, and a wallet that opens on the Budget tab.
* No new permissions and no change to how your data is handled. Installs over 2.3 and keeps
  your data.

### 2.3 (December 2026)

* **Income** next to expenses, and a monthly **cash-flow** card: income, spending, balance and
  the share of your income you kept. Reports show it for any month.
* **Bills and subscriptions** with due dates and repeats (weekly, monthly, yearly), *Paid* and
  *Skip once*, a *Due soon* card, and payments you log regularly offered as bills.
* **Smart insights** on the overview (up to 4 short notes about the month).
* **App lock:** PIN, fingerprint on Android 9+, lock at once or after 1 or 5 minutes, growing
  waits after wrong PINs, screenshots blocked while the lock is on.
* **New look, "Cedar and tiles":** cedar green and gold, arch-shaped cards, the same screens.
* Safer saving and stricter checks of the downloaded exchange rates.
* Signed with the developer's release key, like 2.2: it installs over 2.2 and keeps your data.

### 2.2 (December 2026)

* **Quick add that learns your habits:** an expense logged 3 times gets a one-tap button, with
  Undo; pin or hide buttons; regular payments are marked when due.
* **Your own categories** with their own colour, filter and budget.
* **Budgets per category** next to the monthly budget.
* **Month calendar** to jump to any month.
* **One currency for the whole app**, converter included; the **Egyptian pound** added.
* A **"what's new" tour** after each update; rotation follows Android's auto-rotate switch.

### 2.1 and earlier

* Expenses with amount, currency, category, description and date; a list with search,
  category filters and four sort orders.
* Five currencies (US dollar, Lebanese pound, euro, Saudi riyal, UAE dirham) with live
  exchange rates while the app is open, and offline use with the last good rates.
* A monthly budget, monthly reports with a 6-month trend and spending per category.
* English, French and Arabic (right-to-left), light and dark themes, CSV export and a guided
  tour.

## Privacy in short

* No account, no sign-in, no analytics, no ads, no crash reporting.
* The only network use is downloading the public exchange-rate list from FloatRates while the
  app is open. Nothing about you or your expenses is sent.
* Nothing runs in the background. Android's cloud backup is switched off for this app; your
  own backup file is made only when you ask, and saved only where you choose.
* Full details: [PRIVACY.md](PRIVACY.md).

## Installing

1. Download `ExpenseTracker-2.3.2-standard.apk` from the
   [release page](https://github.com/John318-glitch/expense-tracker-plus-app/releases/tag/v2.3.2)
   (older versions are on the [releases list](https://github.com/John318-glitch/expense-tracker-plus-app/releases)).
2. Open it on the phone and allow installing apps from that source when Android asks.
3. Android may show a Play Protect notice because the app is not from Google Play yet. Choose
   *More details > Install anyway*.

To check the download, compare its SHA-256 with `SHA256SUMS.txt` on the release page:

```
08ff563fe530833b12501429caf5b776527d4a9327cab3b51c4af8587db461ff  ExpenseTracker-2.3.2-standard.apk
```

The app is signed with the developer's release key; its certificate SHA-256 is listed in
[App details](#app-details). Android only installs updates signed with that same key.

## Questions and support

Open an [issue](https://github.com/John318-glitch/expense-tracker-plus-app/issues) on this page.

## Rights and third-party parts

Expense Tracker Plus is not open source; its source code is not published here. Copyright (c)
2026 the owner of this repository. All rights reserved. The app may be downloaded and installed
for personal use; it may not be redistributed, modified or sold without written permission.

The app includes: the LÖVE 11.5 engine (zlib licence), the Poppins, IBM Plex Sans Arabic and IBM Plex Mono
fonts (SIL Open Font Licence 1.1) and Font Awesome Free icons (CC BY 4.0); the font and icon
licences are included in the app. Exchange rates come from [FloatRates](http://www.floatrates.com).
