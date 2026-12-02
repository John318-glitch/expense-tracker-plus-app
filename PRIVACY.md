# Privacy policy: Expense Tracker Plus

*Effective 2 December 2026. Applies to Expense Tracker Plus for Android, version 2.3.1 (package
`com.cmps445.expensetracker`), as published on this page. The earlier policy (version 2.2) is in
this page's history on GitHub.*

Expense Tracker Plus is built so that your financial information stays with you. **The developer
does not collect, receive, store, sell or share any personal data.**

## 1. Information the app stores on your device

To work, the app saves what you enter, **only in its private storage on your device**:

* your expenses and your income (amount, currency, category, description and date);
* your bills and subscriptions (amount, currency, category, next due date and repeat);
* your monthly budget and any limits per category;
* if you turn on the app lock: a salted hash of your PIN (never the PIN itself), your lock
  choices, and the count of wrong PINs with the waiting time;
* your settings (language, theme, currency, tour progress);
* your quick-add choices (pinned and hidden buttons);
* the latest exchange rates.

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
SMS, calls or Bluetooth. While the app lock is on, the app asks Android to block screenshots,
screen recording and its preview in Recent apps.

## 5. Background activity

None. The app does not run in the background, schedule tasks or receive system events. When you
leave the app, it pauses: no exchange-rate download starts until you come back to it.

## 6. Backups

The app turns off Android's automatic cloud backup, so your data is not copied to Google Drive
by Android. Your expenses stay on the phone unless you export them yourself.

## 7. Export and deletion

* **Export:** *Settings > Export to CSV* creates a spreadsheet file of your expenses in the app's
  own data folder, only when you ask for it. What you do with that file is up to you.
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
