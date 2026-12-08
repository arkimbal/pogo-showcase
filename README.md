<p align="center">
  <img src="screenshots/icon.png" alt="POGO app icon" width="96">
</p>

<h1 align="center">POGO: Jump Higher</h1>

<p align="center"><b>Vertical jump and dunk training for athletes and coaches, on iPhone.</b></p>

<p align="center">
  <a href="https://apps.apple.com/us/app/pogo-jump-higher/id6759513760">App Store</a> ·
  <a href="https://pogoapp.app/">Website</a> ·
  <a href="https://www.tiktok.com/@pogo_app">TikTok</a> ·
  <a href="https://www.instagram.com/pogo_app">Instagram</a>
</p>

![POGO screens](screenshots/strip.jpg)

> This repository is a portfolio showcase. The app's source code lives in a separate private repository, so you'll find screenshots, architecture and the story of how it was built here, not the app itself.

---

## The problem

Most athletes who want to dunk train their vertical with random YouTube workouts and no plan. They don't know what to do this week, whether it's working, or when to push and when to rest. Coaches have the opposite problem: a whole roster to test, track and program for, usually in spreadsheets.

## What POGO does

POGO is a live iOS app on the App Store, in the Health & Fitness category.

**For athletes**

- **A 12-week, three-phase program.** Force Foundation (weeks 1 to 4), Elastic Power (weeks 5 to 8) and Game Peak (weeks 9 to 12), with each day's workout laid out.
- **Guided workouts.** Rest timers, set logging, an exercise library with technique notes, and a weekly streak.
- **Sparky, an AI jump coach.** Ask about technique, soreness, recovery or what to focus on this week, and get answers grounded in where you are in the program.
- **AI workout builder.** Describe the session you want ("build me a 20-minute workout") and get one that fits your phase.
- **Progress tracking.** Running and standing vertical, broad jump, 40-yard dash, weight and custom metrics, charted over time against your goal.

**For coaches**

- Team invite codes and roster management
- Batch metric entry on testing day, plus custom team metrics
- Team averages, an A to F skills matrix and live leaderboards
- Assigning workouts to individual athletes, and head-to-head athlete comparisons

Free to start, with Pro and Coach subscriptions inside the app.

## Screens

<p>
  <img src="screenshots/01.jpg" width="19%" alt="Dunk-ready plan">
  <img src="screenshots/02.jpg" width="19%" alt="Three phases, one goal">
  <img src="screenshots/03.jpg" width="19%" alt="Custom workouts">
  <img src="screenshots/04.jpg" width="19%" alt="AI coach Sparky">
  <img src="screenshots/05.jpg" width="19%" alt="Visualize your progress">
</p>
<p>
  <img src="screenshots/06.jpg" width="19%" alt="Track every inch">
  <img src="screenshots/07.jpg" width="19%" alt="Smarter training">
  <img src="screenshots/08.jpg" width="19%" alt="Manage athletes">
  <img src="screenshots/09.jpg" width="19%" alt="Watch your team progress">
  <img src="screenshots/10.jpg" width="19%" alt="Team leaderboards">
</p>

## Architecture

```mermaid
flowchart LR
  Athlete([Athlete<br/>iPhone]) --> App
  Coach([Coach<br/>iPhone]) --> App

  App[POGO iOS app<br/>Expo / React Native] --> DB[(Supabase<br/>Postgres, Auth)]
  App --> Fn[Supabase Edge Functions]
  Fn --> Claude[Anthropic API<br/>Sparky + workout builder]
  App --> RC[RevenueCat<br/>App Store subscriptions]
  RC --> Fn
  Cron[Scheduled jobs<br/>GitHub Actions] --> Fn
  Fn --> Push[Push notifications]
  App -.-> Sentry[Sentry<br/>crash reports]
  App -.-> PostHog[PostHog<br/>product analytics]
```

- **One iPhone app** for both athletes and coaches, with Sign in with Apple.
- **AI runs on the server, not the phone.** Sparky and the workout builder call Claude through Supabase Edge Functions, so no AI keys ship in the app.
- **Subscriptions** go through the App Store with RevenueCat, and a server function keeps each account's plan in sync.
- **Daily push notifications** are sent by a scheduled job, timed for the morning.
- **Coach and team data** is shared through invite codes, with access policies in the database deciding who can see what.
- **Works offline**: workouts save on the device and sync when the phone is back online.

## Stack

| Area | Tool |
|---|---|
| App | Expo (React Native), Expo Router, built and shipped with EAS |
| Backend, sign-in, database | Supabase (Postgres, Auth, Edge Functions) |
| AI coach and workout builder | Anthropic API (Claude) |
| Subscriptions | RevenueCat + App Store |
| Crash reporting | Sentry |
| Analytics | PostHog |
| Scheduled jobs | GitHub Actions |
| Website | pogoapp.app |

## How it was built

I'm not a programmer. I designed and shipped POGO by working with AI coding tools, and I'd rather say that plainly.

My part was the product: the 12-week training method, what an athlete sees each day, what Sparky should and shouldn't say, the coach features, pricing, App Store listing and marketing. AI tools wrote the code under my direction, and I tested every build on my own phone.

Along the way I took it through the full App Store process: TestFlight builds, App Review, privacy labels, subscriptions and in-app purchases, and regular updates since launch (now on version 3.0).

**By the numbers**

- Live on the App Store for iPhone
- On version 3.0, with a redesigned home screen, faster onboarding and offline saving in the latest update
- 30+ app screens, 7 server functions and 69 database migrations
- Athlete and coach experiences in a single app

---

© 2026 Andy Ray Kimball. Screenshots and text are shared for portfolio purposes. All rights reserved.
