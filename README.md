<p align="center">
  <img src="screenshots/icon.png" alt="POGO app icon" width="96">
</p>

<h1 align="center">POGO: Jump Higher</h1>

<p align="center"><b>A 12-week vertical jump and dunk program for iPhone.</b></p>

<p align="center">
  <a href="https://apps.apple.com/us/app/pogo-jump-higher/id6759513760">App Store</a> ·
  <a href="https://pogoapp.app/">Website</a> ·
  <a href="https://www.tiktok.com/@pogo_app">TikTok</a> ·
  <a href="https://www.instagram.com/pogo_app">Instagram</a>
</p>

![POGO screens](screenshots/v31-strip.jpg)

> This repository is a portfolio showcase. The app's source code lives in a separate private repository, so you'll find screenshots, architecture and the story of how it was built here, not the app itself.

---

## The problem

Most athletes who want to dunk train their vertical with random YouTube workouts and no plan. They don't know what to do this week, whether it's working, or when to push and when to rest.

## What POGO does

POGO is a live iOS app on the App Store, in the Health & Fitness category.

- **A 12-week, three-phase program.** Force Foundation (weeks 1 to 4), Elastic Power (weeks 5 to 8) and Game Peak (weeks 9 to 12), built around your equipment and experience, with every session laid out.
- **One set at a time in the gym.** A big rep counter, your weight from last time, one Done button, and a rest timer that starts on its own.
- **Test your jump in seconds.** Log your standing or running vertical on a half-inch dial that tells you when you beat your best.
- **See how close you are to the rim.** The Today screen shows your vertical, the inches you've gained since you started, and how far you are from your dunk goal.
- **Sparky, an AI jump coach.** Ask about technique, soreness, recovery or what to train today, and get answers based on your own numbers and recent workouts.
- **AI workout builder.** Describe the session you want ("build me a 20-minute workout") and get one that fits your phase.

Week 1 and core tracking are free. POGO Pro ($4.99 a month, or $39.99 a year with a 7-day free trial) unlocks the full 12 weeks, unlimited Sparky and the workout builder.

## Screens

<p>
  <img src="screenshots/v31-01.jpg" width="32%" alt="Watch your vertical climb">
  <img src="screenshots/v31-02.jpg" width="32%" alt="One set at a time">
  <img src="screenshots/v31-03.jpg" width="32%" alt="Test your jump in seconds">
</p>
<p>
  <img src="screenshots/v31-04.jpg" width="32%" alt="A 12-week plan built for you">
  <img src="screenshots/v31-05.jpg" width="32%" alt="Nothing to figure out">
  <img src="screenshots/v31-06.jpg" width="32%" alt="Ask a jump coach anytime">
</p>

## Architecture

```mermaid
flowchart LR
  Athlete([Athlete<br/>iPhone]) --> App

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

- **One iPhone app**, with Sign in with Apple, that fits every iPhone from SE to Pro Max.
- **AI runs on the server, not the phone.** Sparky and the workout builder call Claude through Supabase Edge Functions, so no AI keys ship in the app. The server also enforces the free plan's limits (5 Sparky messages, workout builder for Pro), so they can't be bypassed from the phone.
- **Subscriptions** go through the App Store with RevenueCat, and a server function keeps each account's plan in sync.
- **Daily push notifications** are sent by a scheduled job, timed for the morning.
- **Access policies in the database** make sure each athlete can only read and write their own data.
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

My part was the product: the 12-week training method, what an athlete sees each day, what Sparky should and shouldn't say, pricing, App Store listing and marketing. AI tools wrote the code under my direction, and I tested every build on my own phone.

Along the way I took it through the full App Store process: TestFlight builds, App Review, privacy labels, subscriptions and in-app purchases, and regular updates since launch (now on version 3.1).

**By the numbers**

- Live on the App Store for iPhone
- On version 3.1: a calm dark redesign, one-set-at-a-time workouts, a half-inch jump dial, an inches-gained line on Today, and a rating prompt that only appears after a new best jump
- Kept simple: coach mode was removed so every screen serves the athlete trying to dunk
- Prices kept low on purpose: $4.99 a month or $39.99 a year

---

© 2026 Andy Ray Kimball. Screenshots and text are shared for portfolio purposes. All rights reserved.
