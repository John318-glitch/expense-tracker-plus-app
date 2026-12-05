# Expense Tracker Plus

A private, offline-first expense tracker for Android, in **ten languages** (English, Arabic,
French, Spanish, Portuguese, German, Russian, Turkish, Indonesian and Italian), with **147
currencies** and live exchange rates. No account, no ads, no tracking: your expenses stay
on your phone.

**[Download version 2.5.1 (Android 7.0 or newer)](https://github.com/John318-glitch/expense-tracker-plus-app/releases/tag/v2.5.1)**
· **[All versions](https://github.com/John318-glitch/expense-tracker-plus-app/releases)**
· **[What's new](#whats-new-in-each-version)** · **[Privacy policy](PRIVACY.md)**

| | |
|---|---|
| ![Overview: balance, quick add, cash flow and budget (phone, Classic look)](screenshots/phone-overview-english.jpg) | ![The + button: expense or income?](screenshots/phone-add-english.jpg) |
| ![Budget page with its Budget, Bills, Savings and Debts parts](screenshots/phone-budget-english.jpg) | ![Reports: the trend of the last 6 months](screenshots/phone-reports-english.jpg) |
| ![Currency converter with four chosen currencies, Arabic (phone, Cedar look)](screenshots/phone-converter-arabic.jpg) | ![First-start setup: language and currency suggested for the chosen country](screenshots/phone-setup-english.jpg) |
| ![Overview, English (wide layout)](screenshots/pc-overview-english.jpg) | ![Overview, Arabic (wide layout)](screenshots/pc-overview-arabic.jpg) |
| ![Searchable currency list, German](screenshots/phone-currencies-german.jpg) | |

*Screenshots of version 2.5 with sample data (the setup and the currency list are unchanged since 2.4).*

## App details

| | |
|---|---|
| App name | Expense Tracker Plus |
| Package name | `com.cmps445.expensetracker` |
| Current version | 2.5.1 (version code 251) |
| Android | 7.0 or newer (API 24), phones and tablets |
| Permissions | **Internet** (to download exchange rates) and **fingerprint** (only used if you turn on the optional app lock) |
| Signing certificate (SHA-256) | `5e8af70dc04decc0376493e956c9291e07a21232decec29891253697d2e4cb6a` |
| Languages | English, Arabic (full right-to-left layout), French, Spanish, Portuguese, German, Russian, Turkish, Indonesian, Italian |
| Currencies | 147, every currency of the exchange-rate list, each chosen from a searchable list |
| Price | Free, no ads, no in-app purchases |
| Data | Stored only on the device; nothing is collected or shared ([privacy policy](PRIVACY.md)) |

## Features

* **Quick to set up:** on the first start, the app asks only which country you are in (you pick
  it from a list; your location is never read) and your language. Everything else starts with
  the suggested choice for that country, and can be changed later in Settings.
* **Simple to use:** the overview shows your balance, quick add, bills due, this month's cash
  flow and budget, one insight and your latest records. The **+** button asks *expense or
  income?* and only the amount is required; a name or description is optional.
* **Home-screen widget:** one row with **Expense | + | Income** that opens the app straight on
  the right form. It fills the row of your home screen, follows the app's language and light or
  dark theme, and shows no amounts.
* **Income and balance:** add salaries, gifts and refunds; each month shows income, spending,
  the balance and how much of your income you kept.
* **Bills and subscriptions:** rent, phone plans and subscriptions with their next due date and
  how often they come back (daily to yearly), money you pay or receive; a payment that covers
  several months is shared over them in budgets and reports; *Paid* logs the expense and moves the bill on. A *Due soon* card
  shows what is late or due within 7 days (no notifications: nothing runs in the background).
* **Smart insights** on the overview: where the month is heading, categories that went up or
  down, the biggest expense, days without spending. Worked out on the phone from your own data.
* **App lock (optional):** a PIN of 4 to 6 digits, and your fingerprint on Android 9 or newer.
  While the lock is on, screenshots and screen recording of the app are blocked.
* **Quick add that learns:** an expense you log twice with the same amount gets its own one-tap
  button for that amount, with Undo.
  Pin or hide buttons; regular payments (rent, a phone bill) are marked when they are due.
* **Savings goals, debts and loans:** set money aside without counting it as spent, and keep
  track of what you owe and what you are owed.
* **Carry over (optional):** what is left of a month is added to the next month's balance.
* **Budget savings (optional):** what your income leaves above the budget goes into savings
  at once; if you overspend, the extra comes out of those savings and the app tells you how much.
* **Budgets:** set or change the monthly budget straight from the overview; a monthly budget plus optional limits per category; bars turn orange at 75% and red
  at 90%, with a warning when a limit is near or passed.
* **Your own categories** next to the built-in ones, each with its own filter, colour and budget,
  and a ready-made icon picked from its name (Gym, Rent, Coffee...).
* **One currency for the whole app:** pick a currency anywhere and every total, chart and the
  converter switch to it. Each expense keeps the amount and currency it was entered in.
* **Converter with your four currencies:** the converter shows the four currencies you choose;
  they also come first in every currency list.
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

### 2.5.1 (December 2026)

* **Swipes no longer press buttons.** On phones whose screen runs right to the edge, swiping up
  from the bottom to close the app, or in from the side to go back, could press the **+**
  button or a tab under your finger. Now a touch that Android takes for one of its gestures is
  ignored, a finger that slides is treated as a swipe and not a tap, and a touch that starts on
  the very edge of the screen presses nothing. Normal taps work as before.
* No new permissions and no change to how your data is handled. Installs over 2.2 to 2.5 and
  keeps your data.

### 2.5 (December 2026)

* **A simpler overview:** your balance, quick add, bills due, the cash-flow and budget cards,
  one insight (tap *See all* for the rest), a *Top spending* line and your latest records. The
  category chart moved to Reports; the converter opens from the **⇄** button.
* **Set the budget from the overview:** tap the budget card to set or change it.
* **Budget savings:** income minus the budget is saved at once; when you overspend, the extra
  is taken from those savings and the app warns you with the amount. It can be turned off in
  Settings.
* **The + button** asks *expense or income?* with two large buttons. Only the amount is
  required: names and descriptions are optional everywhere.
* **Budget page** in four parts: Budget, Bills, Savings and Debts.
* **Reports** open on the trend of the last 6 months; **Settings** are grouped (General,
  Appearance, Money, Security and privacy, Data, Help) with *Delete all* on its own at the end.
* **A shorter tour** (6 steps); the rest is shown in "what's new".
* **Home-screen widget:** Expense | + | Income in one row as wide as your home screen. Each
  button shows your tap and opens the app on that form (after the app lock, if it is on). It
  uses the app's language and light or dark theme and changes as soon as you change them in
  the app. It shows no amounts and never updates by itself.
* No new permissions. Installs over 2.2 to 2.4.2 and keeps your data.

### 2.4.2 (December 2026)

* **Simpler first start:** the setup asks only your **country and language**. Everything else
  starts with the suggested choice (your country's currency and converter currencies, carry
  over on) and can be changed any time in Settings.
* **Less text on screen:** explanations moved into small **"?" bubbles** next to each term. Tap
  one to read it for a few seconds, or hold it to read it for as long as you hold.
* **Quick fill** in the add form now only offers an entry you logged at least **twice with the
  same amount and details**, like quick add.
* **Smoother updates from older versions:** carry over stays off unless you chose it, an update
  from 2.3 keeps the Cedar look, a pinned quick-add button stays when its amount changes, and
  restoring an older backup keeps your savings and debts.
* No new permissions and no change to how your data is handled. Installs over 2.2 to 2.4.1 and
  keeps your data.

### 2.4.1 (December 2026)

* **Quick add** now offers a one-tap button only for an expense you logged at least **twice
  with the same amount**, and the button adds that amount. An expense whose amount changes
  every time (groceries) no longer gets a button with a guessed amount.
* No new permissions and no change to how your data is handled. Installs over 2.4 and keeps
  your data.

### 2.4 (December 2026)

* **Ten languages:** Spanish, Portuguese, German, Russian, Turkish, Indonesian and Italian join
  English, French and Arabic. The **Arabic was rewritten** to read naturally for native
  speakers; in Lebanon, Syria, Jordan, Palestine and Iraq months use the Levantine names.
* **Every currency** of the exchange-rate list (147), each chosen from a list you can search by
  name or code. The chosen value sits in the middle of its button.
* **First-start setup:** your country (picked by you from a searchable list; the app never
  reads your location), its suggested language and currency or your own, the converter's four
  currencies, light or dark, the look, carry over and the app lock. Each step must be answered,
  and every choice can be changed later in Settings. It also appears once after updating.
* **Converter with your four currencies**, set in Settings or by tapping one in the converter.
* No new permissions. The country you pick stays on the phone (see the
  [privacy policy](PRIVACY.md)). Installs over earlier versions and keeps your data.

### 2.3.3 (December 2026)

This version was not published here separately; it is included in 2.4.

* **Bills** that repeat daily, weekly, monthly, every 2 months, quarterly, half-yearly or yearly,
  and bills you **receive** (rent from a lodger); a payment covering several months is shared
  over them in budgets and reports.
* **Savings goals** and **debts and loans**, on the Budget page.
* **Carry over:** what is left of a month is added to the next (on by default, Settings).
* **Fixes:** *Paid* asks first when a bill is not due yet; the keyboard comes back after Android
  hid it; Backspace works in fields that already hold text.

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
* The country you choose is used only on the phone; your location is never read.
* Nothing runs in the background. The home-screen widget shows no data and is drawn only
  when you place it or while the app is open. Android's cloud backup is switched off for this app; your
  own backup file is made only when you ask, and saved only where you choose.
* Full details: [PRIVACY.md](PRIVACY.md).

## Installing

1. Download `ExpenseTracker-2.5.1-standard.apk` from the
   [release page](https://github.com/John318-glitch/expense-tracker-plus-app/releases/tag/v2.5.1)
   (older versions are on the [releases list](https://github.com/John318-glitch/expense-tracker-plus-app/releases)).
2. Open it on the phone and allow installing apps from that source when Android asks.
3. Android may show a Play Protect notice because the app is not from Google Play yet. Choose
   *More details > Install anyway*.

To check the download, compare its SHA-256 with `SHA256SUMS.txt` on the release page:

```
9e53d5251d4acc6f3ebe51ea3847632603cad7758ff6e21c033836d07b719c16  ExpenseTracker-2.5.1-standard.apk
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
