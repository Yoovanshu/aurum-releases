# Aurum

**A private, offline money tracker for Android** that answers one question honestly: how much money do I actually have?

<p>
  <img src="screenshots/home.png" width="200" alt="Home screen with balance and monthly spending">
  <img src="screenshots/insights.png" width="200" alt="Insights by category">
  <img src="screenshots/home-dark.png" width="200" alt="Home screen in dark mode">
  <img src="screenshots/dues.png" width="200" alt="List of money owed">
</p>

<sub>Screenshots use made-up data.</sub>

## The problem
Most expense trackers assume every payment is yours alone and settled at once. Real life is messier: you pay the whole
bill and get your share back later, a card payment takes days to show, you lend cash to a friend.

## What it does
- **Real-money accounting.** A ₹50 bill split two ways counts as ₹50 spent until the other ₹25 actually comes back.
- **Dues both ways**, with full or part settlement, reminders and reopening.
- **Credit cards**: amount owed, due dates, overpayments and payments the bank has not shown yet.
- **Itemised logging** with one category per item and any number of tags (healthy, protein, eating out).
- **Investments**: mutual, index, gold and silver funds, stocks, PPF and more, with SIPs and gain or loss.
- **Search everything** by text, date range, payment mode, category, tag, person or amount.
- **Weekly and monthly insights**, budgets, recurring bills, savings goals and fixed deposits.
- **Home screen widgets**, PIN and fingerprint lock, light and dark themes.
- **Your data stays on your phone.** No account, no server, no analytics. Export to JSON or CSV.

## Install
Download [`aurum.apk`](aurum.apk) on an Android 8 or newer phone and open it. The app can update itself from this
repository after checking the download's SHA-256.

## Under the hood
| Area | Choice |
|---|---|
| Interface | Preact, hand-written CSS, hand-drawn SVG charts |
| Android shell | Small Java layer around a WebView: storage, backups, alarms, widgets, biometrics, installer |
| Data | Versioned JSON with migrations; money held as whole paise to avoid rounding errors |
| Build | APK assembled without Gradle (`aapt2`, `dx`, `apksigner`) |
| Quality | Unit tests for the money rules, browser tests for the main flows, a separate AI agent reviews changes before release |

The source is kept in a private repository; I am happy to walk through it.

---
Designed and directed by **Yoovanshu Bajaj**, built with Claude Code.
