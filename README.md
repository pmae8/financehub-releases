# FinanceHub

A personal finance tracker and AI money companion: expenses, budgets, savings goals, net worth, bills, subscriptions, Snowball & Avalanche debt payoff, grocery and shopping trip tracking with price-tag scanning, and Nova AI — no bank sync needed. Available on Web, Android, and iPhone.

**Website:** https://financehubs.vercel.app/

## Download the latest version

| Platform | Get it |
|---|---|
| **Android** | [Download FinanceHub.apk](https://github.com/pmae8/financehub-releases/releases/latest/download/FinanceHub.apk) |
| **iPhone** | [Download financehub-unsigned.ipa](https://github.com/pmae8/financehub-releases/releases/latest/download/financehub-unsigned.ipa) and install with [Sideloadly](https://sideloadly.io/) from a Windows or Mac computer, or with [SideStore](https://sidestore.io/) from the phone |

These links always point at the newest release, so they never go stale.

### Android install notes

1. Open the APK link on the phone. Chrome will ask once to allow installs from this source.
2. If Play Protect asks to scan the app, let it - the app scans clean.
3. Tap **Install**. Installing over an older signed release keeps your data.

Once installed, the app checks for updates itself and offers to download and install the next version in-app.

### iPhone install notes

FinanceHub is not on the App Store. It is installed by sideloading with a free Apple ID.

**Sideloadly**

1. Install Sideloadly on a Windows or Mac computer and download the IPA above.
2. In Advanced Options, untick "Use automatic bundle ID" and keep `com.financehub.app`.
3. Connect the iPhone, sign in with your Apple ID, and install.

**SideStore**

1. On the iPhone, install LocalDevVPN from the App Store.
2. On a Windows or Mac computer, install iloader from the SideStore docs and connect the iPhone by cable.
3. Sign in with your Apple ID in iloader and choose Install SideStore.
4. On the phone, trust the developer profile under Settings > General > VPN & Device Management, connect LocalDevVPN, open SideStore and sign in.
5. Download the IPA above in Safari, then in SideStore tap My Apps > + and pick it.

With a free Apple ID the install expires after 7 days; SideStore refreshes it from the phone, Sideloadly needs the computer again. The app reminds you before it expires. Other iPhone users can install the website as an app instead: open it in Safari and choose **Add to Home Screen**.

## What is in this repo

Only releases. Each release carries the signed Android APK, the unsigned iPhone IPA, and `latest.json`, the manifest the app reads to know a newer version exists. The app's source code is private.