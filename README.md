<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Yük Portföyü"></p>

**English** · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md)

# Yük Portföyü Legal

Legal pages for Yük Portföyü, a mobile app for cargo, vessel and voyage calculations, published with GitHub Pages.

**Live site:** https://blgymtr.github.io/yukportfoyu-legal/

## Why it exists

Shipping work involves many small calculations (cargo weights and volumes, freight, stowage, voyage estimates) and paperwork such as charter party forms. Yük Portföyü is a mobile app for these tasks, and because it handles vessel and cargo data, a published privacy policy is required. This repository hosts that policy.

## What it does

- Publishes the app's privacy policy as `index.md`, last updated May 5, 2026.
- Describes the data the app handles: cargo, vessel, calculation and document data, preferences, and anonymous usage and device information for crash reporting.
- States that data is stored locally in SQLite with no cloud sync, and that PDF exports are shared only when the user chooses to.
- Lists the third-party services used: RevenueCat, the Apple App Store and Expo/EAS.
- Explains deletion (individual records, or Settings, Reset All Data) and the rights of the user.

## What it is good for

- Providing the privacy URL for the app store listing.
- Maritime professionals who want to know what happens to the vessel and cargo data they enter.
- Reviewers checking that the app declares its data practices.
- Keeping the policy under version control, so each revision is visible in the git history.

## Ideas for future work

- Add a Turkish version of the policy, since the app and its Feasibility Analysis report ("Uyumluluk Raporu") use Turkish names.
- Format `index.md` with proper Markdown headings and lists; the source is mostly plain lines.
- Add a support page next to the policy.
- Add a Terms of Use page, as the app offers subscriptions through RevenueCat.
- Name the crash and usage reporting service, which the policy describes only in general terms.
- Add a link checker for the external policy URLs and a note on how to request data deletion.

## Screenshots

![Privacy policy page of Yük Portföyü](docs/images/privacy-page.png)

*The top of the privacy policy: introduction and the data the user provides, such as cargo, vessel and calculation data.*

## Pages

- `index.md`: Privacy Policy
