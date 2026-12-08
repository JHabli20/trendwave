<p align="center">
  <img src="assets/banner.svg" alt="TrendWave" width="100%">
</p>

<p align="center">
  <a href="https://trendwaveagency.com/"><img src="https://img.shields.io/badge/Website-trendwaveagency.com-C026D3?style=for-the-badge" alt="Website"></a>
  <a href="https://apps.apple.com/app/id6835212604"><img src="https://img.shields.io/badge/App_Store-v1.0.0-111827?style=for-the-badge&logo=apple&logoColor=white" alt="App Store"></a>
  <a href="https://play.google.com/store/apps/details?id=com.devignlb.trendwave"><img src="https://img.shields.io/badge/Google_Play-live-3DDC84?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12">
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" alt="MariaDB">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

The working app for the creators, agents and owner of one creator agency, in English, Arabic and French. A creator sees their LIVE month, level, reward estimate and reports. The owner sees a queue and a talent list. I designed it, built it and ship it at Devign LLC.

> [!NOTE]
> The source is private because it is client work. This page covers what the product does and how I build and release it.

<table align="center">
  <tr>
    <td align="center"><b>iOS + Android</b><br>both live</td>
    <td align="center"><b>3 languages</b><br>Arabic is fully right-to-left</td>
    <td align="center"><b>Light + dark</b><br>both themes</td>
    <td align="center"><b>Free</b><br>no subscription</td>
  </tr>
</table>

<p align="center">
  <img src="hero/hero.gif" width="260" alt="Short walkthrough of the app">
</p>

<p align="center">
  <img src="screens/01-live-month.webp" width="23%" alt="A creator's LIVE month at a glance">
  <img src="screens/03-coach.webp" width="23%" alt="The optional AI coach">
  <img src="screens/05-owner-home.webp" width="23%" alt="Owner home">
  <img src="screens/06-talent-list.webp" width="23%" alt="Talent list sorted by diamonds">
</p>

<p align="center"><sub>Screens from the public store listing. All data is demo data.</sub></p>

## What it does

- The month at a glance: diamonds, valid days, LIVE hours and progress to the next level.
- A reward estimate: the value of the diamonds times the creator's share, with tier bonuses. Settlement happens outside the app.
- Levels and what each one needs, and LIVE activity over a week, a month or a quarter.
- Weekly and monthly reports with a "try this week" step.
- Messaging between creators and agents or the team, with one thread per creator and agent. A creator can report a message or block a person.
- Events, announcements, polls and short lesson videos.
- An owner view with agency diamonds, a queue, a talent list sorted by diamonds, applicants, boosts, PK matches, agent statements and reward rules.
- Agent sign-up inside the app, with invite links and codes.
- The app is free, sells nothing and only shows figures. Nothing is written back to TikTok.

## How it is built

```mermaid
flowchart LR
  APP["Mobile app<br/>React Native + Expo"] --> API
  WEB["Web admin console<br/>React"] --> API
  API["Laravel 12 API<br/>role-based access"]
  API --> DB[("MariaDB<br/>real tenant + demo tenant")]
  API --> AI["Opt-in AI coach"]

  classDef client fill:#DBEAFE,stroke:#3B82F6,color:#0B1220
  classDef core fill:#DCFCE7,stroke:#22C55E,color:#0B1220
  classDef data fill:#FEF3C7,stroke:#D97706,color:#0B1220
  classDef ai fill:#F3E8FF,stroke:#A855F7,color:#0B1220
  class APP,WEB client
  class API core
  class DB data
  class AI ai
```

- **Three languages, one of them right-to-left.** English, Arabic and French share one set of screens, and Arabic mirrors the whole layout.
- **Per-agency reward rules.** The owner sets the reward rules and each creator's estimate follows them, tier bonuses included.
- **Role-based access.** Creator, agent and owner get different home screens and different data.
- **A real tenant and a separate demo tenant.** Store review and screenshots use the demo tenant with synthetic data.
- **Figures only.** The app reads and shows data. It never changes anything in TikTok and moves no money.
- **Built from a shared base.** It starts from the same base as my earlier white-label apps, with its own design, its own server and its own admin console for the agency owner.

## How I ship it

- Version 1.0.0 went through TestFlight and App Store review, with a separate Android build on Google Play.
- Over-the-air updates go to a testing channel first, and the previous update stays ready to republish if a release has to be undone.
- A backend release goes live only after a green full test run and an independent check, and each release records the previous version so it can be restored.
- Store reviewers use the whole app on the demo tenant without touching any real data.
- The in-app TikTok connection is switched off until a later store release, instead of shipping it half ready.

## AI features

There is one, the optional AI coach. It answers questions about the creator's month and the agency tools, and only after the creator agrees.

<p align="center">
  <sub>Built by <a href="https://www.linkedin.com/in/jad-habli/">Jad Habli</a> · <a href="https://github.com/JHabli20">More work</a></sub>
</p>
