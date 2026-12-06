# TrendWave Agency

The working app for the creators, agents and team of one creator agency, in English, Arabic and French. I designed, built and ship it at Devign LLC.

**At a glance**

- **What it is:** a creator sees their LIVE month, level, reward estimate and reports. The owner sees a queue and a talent list.
- **Who uses it:** creators, agents and the agency's owner and staff. Anyone 18 or older can create an account and apply as a creator or an agent. The team confirms them before their figures show.
- **Stack:** React Native with Expo, TypeScript, Laravel 12, MariaDB, Docker, and a React web admin console.
- **Languages:** English, Arabic (full right-to-left layout) and French, with light and dark mode.
- **Links:** [Website](https://trendwaveagency.com/) | [App Store](https://apps.apple.com/app/id6835212604) | [Google Play](https://play.google.com/store/apps/details?id=com.devignlb.trendwave)

![Short demo of the app](hero/hero.gif)

<p>
<img src="screens/01-live-month.png" width="23%" alt="screen 1">
<img src="screens/03-coach.png" width="23%" alt="screen 2">
<img src="screens/05-owner-home.png" width="23%" alt="screen 3">
<img src="screens/06-talent-list.png" width="23%" alt="screen 4">
</p>

Screenshots are from the public store listing. All data shown is demo data.

## What I built

- Month at a glance: diamonds, valid days, LIVE hours and progress to the next level.
- Rewards: the value of diamonds times the creator's share, with tier bonuses. It is an estimate; settlement happens outside the app.
- Levels and what each one needs, and LIVE activity over a week, a month or a quarter.
- Weekly and monthly reports with a "try this week" step.
- Messaging between creators and agents or the team, with report a message and block a person. There is one thread per creator and agent.
- Events, announcements, polls and short lesson videos.
- Owner view: agency diamonds, a queue, a talent list sorted by diamonds, applicants, boosts, PK matches, agent statements and reward rules.
- Agent sign-up inside the app, with invite links and codes.
- Account deletion in the app. The app is free, has no subscription, sells nothing and shows figures only. Nothing is written back to TikTok.

## Key technical decisions

- **Three languages, one of them right-to-left.** English, Arabic and French share one set of screens. Arabic mirrors the whole layout.
- **Per-agency reward rules.** The owner sets the reward rules, and the creator's estimate follows them, including tier bonuses.
- **Role-based access.** Creator, agent and owner see different home screens and data.
- **A real tenant and a separate demo tenant.** Store review and screenshots use a demo tenant with synthetic data.
- **Figures only, nothing written back.** The app reads and shows data. It never changes anything in TikTok and moves no money.
- **Built from a shared base.** It starts from the same base as my earlier white-label apps, with its own design, its own server and its own admin console.
- **Own admin console.** The agency owner works from a web admin console.

## How I ship safely

- **Store releases.** Version 1.0.0 went through TestFlight and App Store review, with a separate Android build on Google Play.
- **Over-the-air updates with a rollback.** Updates go to a testing channel first. The previous update stays ready to republish if a release has to be undone.
- **Backend releases** go live only with a green full test run and an independent check, and each release records the previous version so it can be restored.
- **A demo tenant for review,** so the store reviewers use the whole app without any real data.
- **In-app TikTok connection is switched off** until a later store release, instead of shipping it half ready.

## AI features

- **Optional AI coach.** It answers questions about the creator's month and the agency tools, and only after the creator agrees.

The AI model provider varies by app.

## Links

| | |
|---|---|
| Website | https://trendwaveagency.com/ |
| App Store | https://apps.apple.com/app/id6835212604 (current iOS version 1.0.0) |
| Google Play | https://play.google.com/store/apps/details?id=com.devignlb.trendwave |

## What I'd do next

- Add Android screenshots. The images here come from the iPhone store listing.
- Turn on the in-app TikTok connection in a later store release, once it has been through its own testing.
- Add more automated tests around the coach.

Not affiliated with TikTok or ByteDance.

## Contact

[Jad Habli on LinkedIn](https://www.linkedin.com/in/jad-habli/)

Case study only, source code is private.
