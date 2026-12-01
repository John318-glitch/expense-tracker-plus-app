# Expense Tracker Plus

A private, offline-first expense tracker for Android, in **English, French and Arabic**, with
**six currencies** and live exchange rates. No account, no ads, no tracking: your expenses stay
on your phone.

**[Download version 2.2 (Android 7.0 or newer)](https://github.com/John318-glitch/expense-tracker-plus-app/releases/tag/v2.2)**
· **[Privacy policy](PRIVACY.md)**

| | |
|---|---|
| ![Overview, English (wide layout)](screenshots/pc-dashboard-english.jpg) | ![Overview, Arabic (phone layout)](screenshots/phone-dashboard-arabic.jpg) |
| ![Currency converter, French (phone layout)](screenshots/phone-converter-french.jpg) | ![Overview, Arabic (wide layout)](screenshots/pc-dashboard-arabic.jpg) |

*Screenshots from version 2.1 with sample data. Version 2.2 adds the Egyptian pound and the
features below.*

## App details

| | |
|---|---|
| App name | Expense Tracker Plus |
| Package name | `com.cmps445.expensetracker` |
| Current version | 2.2 (version code 220) |
| Android | 7.0 or newer (API 24), phones and tablets |
| Permissions | **Internet only** (to download exchange rates) |
| Signing certificate (SHA-256) | `5e8af70dc04decc0376493e956c9291e07a21232decec29891253697d2e4cb6a` |
| Languages | English, French, Arabic (full right-to-left layout) |
| Currencies | US Dollar, Lebanese Pound, Euro, Saudi Riyal, UAE Dirham, Egyptian Pound |
| Price | Free, no ads, no in-app purchases |
| Data | Stored only on the device; nothing is collected or shared ([privacy policy](PRIVACY.md)) |

## Features

* **Quick add that learns:** an expense you log 3 times gets its own one-tap button, with Undo.
  Pin or hide buttons; regular payments (rent, a phone bill) are marked when they are due.
* **Budgets:** a monthly budget plus optional limits per category, with warnings at 80% and
  when over.
* **Your own categories** next to the built-in ones, each with its own filter, colour and budget.
* **One currency for the whole app:** pick a currency anywhere and every total, chart and the
  converter switch to it. Each expense keeps the amount and currency it was entered in.
* **Live exchange rates** while the app is open, checked before use; works offline with the last
  good rates.
* **Reports:** monthly totals, a 6-month trend, spending per category and a month calendar.
* **Expenses list** with search, category filters and four sort orders.
* Light and dark themes, CSV export, a guided tour, and a "what's new" tour after each update.

## Privacy in short

* No account, no sign-in, no analytics, no ads, no crash reporting.
* The only network use is downloading the public exchange-rate list from FloatRates while the
  app is open. Nothing about you or your expenses is sent.
* Nothing runs in the background. Android's cloud backup is switched off for this app.
* Full details: [PRIVACY.md](PRIVACY.md).

## Installing

1. Download `ExpenseTracker-2.2-standard.apk` from the
   [release page](https://github.com/John318-glitch/expense-tracker-plus-app/releases/tag/v2.2).
2. Open it on the phone and allow installing apps from that source when Android asks.
3. Android may show a Play Protect notice because the app is not from Google Play yet. Choose
   *More details > Install anyway*.

To check the download, compare its SHA-256 with `SHA256SUMS.txt` on the release page:

```
42838769db9b62aeddd7d70911a1f00031f74e606e86c4727b0fc65500d513a8  ExpenseTracker-2.2-standard.apk
```

The app is signed with the developer's release key; its certificate SHA-256 is listed in
[App details](#app-details). Android only installs updates signed with that same key.

## Questions and support

Open an [issue](https://github.com/John318-glitch/expense-tracker-plus-app/issues) on this page.

## Rights and third-party parts

Expense Tracker Plus is not open source; its source code is not published here. Copyright (c)
2026 the owner of this repository. All rights reserved. The app may be downloaded and installed
for personal use; it may not be redistributed, modified or sold without written permission.

The app includes: the LÖVE 11.5 engine (zlib licence), the Poppins and IBM Plex Sans Arabic
fonts (SIL Open Font Licence 1.1) and Font Awesome Free icons (CC BY 4.0); the font and icon
licences are included in the app. Exchange rates come from [FloatRates](http://www.floatrates.com).
