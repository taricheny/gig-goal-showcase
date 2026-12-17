# Gig Goal

<img src="assets/ios-icon.png" alt="Gig Goal app icon" width="110" align="right">

**An iPhone app that helps independent workers turn unpredictable earnings into a weekly plan.**

[View on the App Store](https://apps.apple.com/us/app/gig-goal/id6817406291) · [Developer website](https://gig-goal.gptauteur.chatgpt.site)

**Creator:** Carlos Tariche · **Current release:** 1.1.0 (December 2, 2026)

## The problem

Gig workers often know what they earned but not what they actually kept after expenses, how their time translates into an hourly rate, or how much work remains to hit the week's target.

Gig Goal brings those questions together in a simple, local-first earnings planner, informed by my own experience working in delivery.

## What the app does

- **Weekly planning:** set gross or net income goals and an expected hourly rate.
- **Shift logging:** record earnings, shift duration, mileage and expenses; edit or delete entries.
- **Profit calculations:** subtract recorded expenses and an optional vehicle-cost estimate to calculate net earnings and weighted hourly pay.
- **Goal forecasting:** estimate the remaining hours and shifts needed using actual weekly results or the initial planned rate.
- **History and exports:** review previous weeks, share summaries and export records as CSV.
- **Local-first experience:** save records on the device without a required account or server.

See the [App Store listing](https://apps.apple.com/us/app/gig-goal/id6817406291) for the published interface and screenshots.

## Technical architecture

| Layer | Technology |
| --- | --- |
| Mobile UI | React Native, Expo SDK 57, TypeScript |
| State and persistence | React Context, AsyncStorage |
| Validation | Zod |
| Shared logic | npm workspaces |
| Automated tests | Vitest |
| Release tooling | Expo Application Services (EAS) Build and Submit |

The project separates application screens, earnings and forecasting logic, and reusable infrastructure into three modules:

```text
apps/gig-goal        Mobile application and screen flows
packages/gig-core   Earnings, duration, calendar and forecasting logic
packages/studio     Shared UI, persistence and CSV helpers
```

## Engineering decisions

- Monetary calculations use integer cents.
- Shift durations preserve exact minutes.
- Hourly rates are weighted by time worked rather than averaged per shift.
- Data is validated before saving, and storage writes are serialized.
- CSV export handles quoting and mitigates spreadsheet formula injection.
- The source includes 25 automated test cases covering calculation edge cases, date handling, storage errors, exports and shared helpers.

## Release history

| Release | Date | Milestone |
| --- | --- | --- |
| 1.0 | October 15, 2026 | Initial App Store release |
| 1.1.0 | December 2, 2026 | Hours-and-minutes shift entry and duration formatting across the app |

## Development approach

I built Gig Goal through an AI-assisted development workflow with ChatGPT Astra, translating a real-world problem into product requirements, iterating on the interface and functionality, and publishing the application through Expo and Apple's App Store.

The app demonstrates product design, mobile development, business logic, local persistence, testing and release management.

## Source and availability

This repository is a public portfolio case study. The production source code is maintained separately and is not included here. The published app is available on iPhone.

The app uses recorded costs and planning assumptions, not tax calculations, automated gig-platform imports or guaranteed forecasts.

© 2026 Carlos Tariche. All rights reserved.
