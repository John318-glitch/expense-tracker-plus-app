# Privacy policy: Expense Tracker Plus

*Effective 5 December 2026. Applies to Expense Tracker Plus for Android, versions 2.5 and 2.5.1 (package
`com.cmps445.expensetracker`), as published on this page. Earlier policies (versions 2.2 to
2.4.2) are in this page's history on GitHub.*

Expense Tracker Plus is built so that your financial information stays with you. **The developer
does not collect, receive, store, sell or share any personal data.**

## 1. Information the app stores on your device

To work, the app saves what you enter, **only in its private storage on your device**:

* your expenses and your income (amount, currency, category, description and date);
* your bills and subscriptions (amount, currency, category, next due date, repeat, and whether
  you pay or receive them), and how a payment covering several months is shared over them;
* your savings goals and what you set aside for them, and the debts and loans you record (the
  amount, dates and the name you give the other person);
* your monthly budget and any limits per category;
* if you turn on the app lock: a salted hash of your PIN (never the PIN itself), your lock
  choices, and the count of wrong PINs with the waiting time;
* your settings (language, theme, look, currency, carry over, budget savings, the four
  converter currencies, tour and setup progress);
* the **country you choose** in the setup or in Settings. The app never reads your location,
  your phone's region or its language settings: only what you pick from the list. It is used on
  the phone to suggest a language and currencies and to show month names the way they are said
  there;
* your quick-add choices (pinned and hidden buttons);
* the latest exchange rates;
* after you restore a backup: a copy of the data it replaced, so that *Undo* can bring it back
  (removed by *Delete all expenses*).

This information never leaves your device through the app. Other apps cannot read it (Android's
app sandbox). The app does not create an account and does not ask for your name, e-mail address,
phone number or location.

## 2. Information the developer collects

**None.** The app contains no analytics, advertising, crash-reporting or tracking code and no
third-party service that collects data.

## 3. Internet use

The app uses the internet for **one thing only**: downloading the public list of exchange rates
from FloatRates (`www.floatrates.com`), so that amounts can be converted between currencies.

* It happens only while the app is open on screen: at start-up, then every hour, and when you
  tap *Update now*. If a download fails (for example without internet), it tries again after
  30 seconds, then at most every 5 minutes.
* The request contains only a general browser name (`Mozilla/5.0`), so it does not even reveal
  which app is asking. It contains no information about you, your expenses or your device.
* As with any web request, the FloatRates server can see your internet (IP) address; their own
  privacy policy applies to their server.
* Without internet, the app keeps working with the last saved rates.

## 4. Permissions

The app asks Android for two permissions:

* **Internet**, for the exchange rates (section 3);
* **Use biometric hardware**, only for the optional fingerprint unlock of the app lock. Android
  shows its own fingerprint dialog and tells the app only whether it succeeded; the app never
  sees or stores your fingerprint.

It does not access your contacts, photos, files, camera, microphone, location, notifications,
SMS, calls or Bluetooth. It has no storage permission: when you import a file, restore a backup
or save one (section 6 and 7), Android's own file picker or Save dialog lets the app read or
write **only the one file you pick, once**; the app keeps no lasting access to it or to its
folder. While the app lock is on, the app asks Android to block screenshots,
screen recording and its preview in Recent apps.

## 5. Background activity

None. The app does not run in the background or schedule tasks. When you leave the app, it
pauses: no exchange-rate download starts until you come back to it.

**Home-screen widget (optional).** If you place the app's widget (Expense | + | Income) on your
home screen, Android runs a few lines of the app's code when you place it, to draw its buttons.
The widget never updates by itself, shows no amounts and reads none of your records. To show the
app's language and light or dark theme, it reads those two settings from the app's own storage;
it is redrawn only while the app is open, when you change them. A tap on a button opens the app;
only Android can send events to the widget, and no other app can open the screen behind it.

## 6. Backups

The app turns off Android's automatic cloud backup, so your data is not copied to Google Drive
by Android. Your expenses stay on the phone unless you export them or save a backup yourself.

* **Save backup** (*Settings*) makes one file with your expenses, income, budgets, bills,
  savings, debts and loans, quick-add choices and your look, theme, language, currency, country
  and carry-over settings. It never contains your
  PIN, app-lock data or the exchange rates. Android's Save dialog asks where to put it; the app
  sends it nowhere else. Where you keep that file (and who can read it there) is up to you.
* **Restore a backup** reads one file you pick. The app checks that it is a complete backup made
  by this app and asks before replacing your data.

## 7. Export and deletion

* **Export:** *Settings > Export to CSV* creates a spreadsheet file of your expenses only when you
  ask for it, saved where you choose with Android's Save dialog. What you do with that file is
  up to you.
* **Import:** *Settings > Import from another app* reads the one CSV or Excel file you pick and
  adds its records to the app on your phone, after showing you a preview. Nothing is sent
  anywhere.
* **Deletion:** *Settings > Delete all expenses* erases your expenses. Uninstalling the app
  removes all of its data (expenses, income, bills, budgets, lock and settings) from the device.

## 8. Children

The app is not directed at children and collects no data from anyone, including children.

## 9. Changes to this policy

If the app's handling of data changes, this page will be updated first, with a new effective
date. The history of this page is visible on GitHub.

## 10. Contact

Questions about this policy or the app: open an
[issue](https://github.com/John318-glitch/expense-tracker-plus-app/issues) on this page.
