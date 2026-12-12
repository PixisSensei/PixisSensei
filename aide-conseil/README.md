# Aide & Conseil

**A private community app for a Belgian non-profit, live on the App Store and Google Play.**

[![App Store](https://img.shields.io/badge/App%20Store-Download-0D96F6?style=flat&logo=appstore&logoColor=white)](https://apps.apple.com/be/app/aide-conseil/id6817137175)
[![Google Play](https://img.shields.io/badge/Google%20Play-Download-414141?style=flat&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=be.aideconseil.app)
[![Website](https://img.shields.io/badge/Website-aideetconseil.org-0E1526?style=flat)](https://aideetconseil.org)

**Built by:** [Jym-Alexandre Nkana](https://github.com/PixisSensei), through my company [Wavydream](https://wavydream.com)

![Five screens of the app in light mode: the feed, a post with its replies, a banquet with its menu poll, an admission vote and a member profile](images/screens-light.png)

<sub>Screens from the app's design system, filled with fictional members. The shipped app is built on the same design.</sub>

## Overview

ASBL Aide & Conseil is a selective circle of about thirty members who help each other with professional and personal questions. They needed a private place to do it: a forum, a member directory, private messages, events, and the association's own governance votes, on iPhone and Android.

I took the project from the client's specification to both stores as the sole developer, under a fixed-price contract with Wavydream. That covered product and UX design, the design system, the mobile app, the database and back end, transactional e-mail, the website, and store publication. First commit in August 2026, live on both stores in December 2026.

### What members can do

- **Forum.** Three fixed categories (Aides, Conseil, Discussion générale), posts with photos and documents, comments, upvotes.
- **Directory.** Member profiles with areas of expertise and career history, to find who can help on a subject.
- **Private messages.** Realtime one-to-one conversations with attachments, typing and presence indicators, and a thread for each working group.
- **Events.** Proposals with polls on dates and places, the twice-yearly banquet, working groups, and an invitation mail with an `.ics` attached.
- **Governance.** Admission and exclusion votes, secret, with thresholds counted against the whole membership.
- **Membership.** Members join by invitation, or apply publicly and enter as prospects with limited access until an admission vote, opened automatically the day after the banquet they attended.
- **Dues.** Each member sees the state of their dues. Payment happens outside the app, by a Stripe link sent by e-mail.
- **Safety.** Members report content and the administrator hides or deletes it, any member can block another, everyone accepts the charter, and an account can be deleted from the app.
- **Three languages.** French, English and Dutch, with on-demand translation of posts and events. Light and dark mode.

## Architecture

```
 iOS / Android app                      aideetconseil.org
 React Native · Expo Router             Cloudflare Workers: website, privacy policy,
 role-based route groups                sign-in page, dues page, document links
        │ public anon key + the member's JWT        │
        ▼                                           ▼
 Supabase ─────────────────────────────────────────────────────────────────────
  Auth       passwordless magic link · roles: super-admin · member · prospect
  Postgres   40 tables, Row-Level Security on every one of them
             ├─ message trigger ──► realtime.send ──► Broadcast to participants
             ├─ notification rows ──► send-push ──► Expo Push ──► APNs / FCM
             ├─ event trigger ──► send-event-mail ──► Brevo, with an .ics
             └─ pg_cron: open and close votes, dues reminders, exports, cleanup
  Storage    forum files (members) · message files (participants only) · avatars
  Edge       delete-account · translate (DeepL, cached) · Stripe Checkout + webhook
  Functions  dues reminders and export · invitations · candidature refusal
```

## Engineering highlights

### The database is the security boundary
The anon key ships inside the app binary, so anyone can call the API directly. The app's route guards (one route group per role) only decide which screens appear. What a caller can read or write is decided by Postgres: all 40 tables are under Row-Level Security, with 133 table policies and 11 storage policies. A prospect who bypasses the UI still gets nothing from the forum. Private messages have no administrator override at all, and message files live in their own bucket, readable by the conversation's participants only.

### A secret ballot that no query can break
One member, one vote means the database has to know who voted. The rule that keeps it secret is a single policy: a ballot row is readable only by its voter, with no admin exception. Counts reach the app through a `security definer` function that returns the totals and the caller's own choice, never a row naming anyone else. No screen can show who voted which way, because no query can answer it. Thresholds are two thirds of the *members*, not of the ballots cast, so abstaining makes admission harder, as the association intended. `pg_cron` opens admission votes the day after each banquet and closes votes when they are due.

### Realtime messaging, chosen by measurement
I measured three Supabase Realtime transports against the project before building messaging:

| Transport | p50 | p95 |
|---|---|---|
| Broadcast, client to client | 31 ms | 51 ms |
| **Broadcast from the database (chosen)** | **60 ms** | **304 ms** |
| Postgres Changes | 334 ms | 572 ms |

Client-to-client broadcast is faster but knows nothing about the database: the client would write the row and broadcast separately, and a message whose save failed could still reach the recipient. With a trigger calling `realtime.send`, the stored message and the realtime event come from the same write, for about 30 ms more.

### Store review rules as engineering constraints
- **User-generated content (App Review 1.2).** Reporting, hiding and deleting content, blocking a member, and accepting the charter before writing. Blocking is enforced by the database: a restrictive policy on posts and comments, so the feed, search, profiles and notification links all agree without each query having to remember it, and the private conversation between the two closes in both directions.
- **Account deletion.** It runs in an Edge Function that takes no user id: it deletes whoever the verified JWT says is calling, so a crafted request cannot delete someone else. Storage is swept first, because files would otherwise outlive the account.
- **Payments (App Review 3.1.3).** Dues are paid outside the app and the app doesn't point to where. The database enforces it: a member cannot read any payment or amount, not even their own, and the app only receives a status: exempt, dormant, in order, pending or overdue.
- **Push privacy.** A notification says who wrote, never what. The message text never leaves the EU in a push payload.

### A launch-night bug: sign-in links spent before the tap
The evening the club opened, one member's iPhone fetched every sign-in link twice, a second apart. The first fetch spent the one-time token and the app only ever received "link expired". A mail scanner did the same to another member minutes later. Sign-in mails now open a page on the association's domain that spends nothing when it loads. The token is exchanged once, when the member taps, and the session is handed to the app by a button that can be tapped again without a new request.

### Translation without opening a side door
Posts are translated only when a reader asks, which lets the privacy policy promise that text reaches the translator only on request. The DeepL key stays in an Edge Function. Results are cached in a table with no policy, so only the function can read it, and thirty members translating the same post cost one call. The function reads the source text with the caller's own token, so it can't return anything the caller's policies don't already allow.

### Problems a single tester can't see
Before launch I audited the app for what only appears with forty people online. One example: the messages list announced the member's presence on every open conversation channel, while only the open thread displays it. Presence traffic grew roughly with the square of the circle's size and was invisible with one tester. Presence is now announced only where a screen asks for it, with tests. Another: avatars went up at full sensor size to fill a 42-point circle. They are now resized on the phone before upload, because server-side image transforms aren't on the free plan the association runs on. On a photo-like test image, 775 KB becomes 29 KB.

## Design

The association asked for an identity worthy of the community. The design system came first: tokens, component rules and mockups of every screen, three visual directions presented to the client, and the chosen one redrawn on the real screens. The association's coat of arms is used as supplied, never reinterpreted. Night blue and brushed gold, Bricolage Grotesque, Hanken Grotesk and IBM Plex Mono, a complete dark theme, native iOS controls through `@expo/ui`, and haptic feedback.

![The same screens in dark mode: feed, conversation, banquet, governance and a member profile](images/screens-dark.png)

## Quality

| | |
|---|---|
| **Type safety** | Strict TypeScript across app and tests |
| **Tests** | 766 unit and component tests (Jest, React Native Testing Library) run in CI on every push. A separate RLS suite of 254 cases in 14 files signs in as each role against the real project before every release. It stays out of CI on purpose, so that no fork or pull request can reach the association's database. |
| **Database** | 67 versioned SQL migrations, 40 tables under RLS, 133 table policies and 11 storage policies, 113 SQL functions, 57 triggers, 7 `pg_cron` jobs |
| **Decisions** | 11 architecture decision records, from the realtime transport to the voting engine |
| **CI/CD** | GitHub Actions: lint, typecheck and tests. The website deploys itself to Cloudflare Workers from the repository with a pinned toolchain. |
| **Size** | About 37,000 lines of TypeScript in the app, 15,000 lines of tests and 3,900 lines of Edge Functions, across 52 screens |

## Tech stack

| Layer | Technology |
|-------|-----------|
| **Mobile** | React Native 0.86, Expo SDK 57, Expo Router, Reanimated, `@expo/ui`, expo-notifications, expo-updates |
| **Back end** | Supabase: PostgreSQL 17 (RLS, PL/pgSQL, `pg_cron`, `pg_net`), Auth, Storage, Realtime Broadcast, Edge Functions (Deno) |
| **Integrations** | Expo Push (APNs, FCM), Stripe Checkout and webhooks, DeepL, Brevo (DKIM-aligned mail), ICS |
| **Web** | Cloudflare Workers |
| **Build & release** | EAS Build (iOS built in the cloud from a Windows machine), EAS Submit, over-the-air updates, GitHub Actions |
| **Testing** | Jest, jest-expo, React Native Testing Library |
| **Development** | Claude Code and Codex, with implementer and reviewer agents |

## What this project taught me

- **Shipping to the stores is engineering work.** Apple and Google rules on user content, account deletion and payments shaped the schema, not just the listing.
- **Privacy is a design input.** Secret ballots, private messages the administrator cannot read, push payloads that name who and not what.
- **Measure before choosing.** The realtime transport, image sizes and presence traffic all got numbers before a decision.
- **Working with a non-technical client.** Turning a specification into a fixed-price scope, getting design decisions approved, and taking the app through review on both stores.

---

*Client project: the source code is private. This page is a case study. Happy to walk through the code in an interview.*
