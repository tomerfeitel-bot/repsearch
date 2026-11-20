---
layout: legal
title: Privacy Policy
permalink: /privacy/
---

# Gainora Privacy Policy

_Last updated: November 20, 2026._

Gainora is a workout-tracking and training-comparison app for adults on iOS and Android. This policy explains what we collect, why we use it, and the controls available to you.

## Who we are

Gainora is run by Tomer Feitelberg, an independent developer based in Israel ("we", "us"), who decides how your data is used and is responsible for it. Contact: repsearch.app@gmail.com. The [Terms of Use](../terms/) and the [health and safety disclaimer](../disclaimer/) also apply.

## Data we collect

- **Account data:** email, username, an account identifier, your date of birth (required at sign-up to confirm you are 18 or older), authentication records, optional profile details (gender, years training, training split, gym type, and a bio), app settings such as your units and the body shown on the muscle model, a history of when you turned benchmark contribution on or off, and when you agreed to how your bodyweight is used. Supabase Auth handles passwords; Gainora never receives your plaintext password. If you sign up with email, your date of birth is also kept with your sign-in record. If you sign in with Apple, we receive the account identifier and the email address Apple shares. If you sign in with Google, we receive the account identifier, email address, name and profile photo link Google shares; the name and photo are kept only in the sign-in record and are not shown in Gainora.
- **Training data:** workouts, sets, exercises, notes, records, templates, programs, program runs, workout history you import from another app's export file, and progress values derived from them.
- **Bodyweight:** entries you type in, including one you give during setup, saved only after you agree, the first time, to how it is used. Bodyweight is used to place your lifts in a bodyweight-relative strength class, to judge your records on bodyweight exercises, to choose the group your own standing is compared within, and to show your own trend; if you opt into benchmark contribution, it also decides which bodyweight-matched groups your lifts count in. A record on a bodyweight lift keeps the bodyweight it was judged with, visible only to you.
- **Community data:** programs and workouts you publish, posts you make to the feed, comments on program and workout pages, likes, saves, follows and follow requests, comparison requests and what you chose to share in them, blocks, and reports.
- **Notification token:** alerts for follows and comparison requests are on by default. Once you allow notifications on your device, for any reason, its push token is stored so those alerts can be delivered. It is removed when you turn the alerts off or sign out. Rest timers and training reminders are scheduled on your device and need no token.
- **Operational data:** limited server logs, server error reports, app crash reports, and non-identifying reliability metrics used to secure and operate Gainora. A crash report carries the error, the app version (including the app update it runs), and the device model and operating system. It does not carry your workouts, bodyweight, email, or username.

We do not read Apple Health or Health Connect, and we do not collect sleep, nutrition, recovery, body-measurement, or wearable data. We do not collect contacts, precise location, or advertising identifiers. Gainora has no ads, does not sell data, and does not use data for cross-app tracking.

## How we use data

Training data powers your workout history, charts, records, templates, programs, and personal progress.

**Benchmark contribution is optional and off by default.** If you opt in, progress values derived from your workout logs may enter minimum-size benchmark groups and the recorded-progress summaries shown on program pages. Groups are formed from training-relevant details such as the exercise, starting performance, training experience, gender, and bodyweight class. No standing comparison is drawn from fewer than 20 members (30 once matched on gender), no program summary or typical-member figure from fewer than ten, and no summary shows an individual's values or whether a particular person is included. You can still log, see your personal progress, and browse programs when opted out.

Program summaries describe what members who ran a program logged. Gainora does not run experiments, does not conduct health-related human-subject research, and does not claim that a program causes an outcome.

## Why we may use it

- **To provide the app you signed up for** (performing our agreement with you): your account, training logs, records, progress, posts, follows, comparisons, notifications, and the date-of-birth check.
- **With your consent:** bodyweight, and benchmark contribution. You can withdraw either at any time. Deleting every entry in You → Settings → Profile details → Bodyweight history and trend removes your current bodyweight and withdraws your bodyweight agreement, so Gainora asks again before saving another; records on bodyweight lifts keep the bodyweight they were judged with until you delete those workouts or your account. Turn benchmark contribution off in Settings. Withdrawing does not affect what was done before.
- **To keep Gainora safe and working** (our legitimate interests, and our legal obligations where they apply): anti-bot checks, moderation of reports, crash reports, server logs, and banning abusive accounts.

We do not use your data for advertising, sell it, or make decisions about you that have legal or similarly significant effects.

## Who can see what

- **Private to you:** workout history, records, lift trends, notes, templates, and bodyweight. These never appear in rankings, feeds, or another member's view of you unless you post or share a specific item.
- **Your profile:** other members see your username, avatar, bio, and follower and following counts, and can find you by username; a private account shows non-followers only its username. Your gender, years training, date of birth and bodyweight are never shown to anyone; they are used only to choose comparison groups: the group your own standing is compared within, your estimated starting levels, and, if you opt into benchmark contribution, which groups your lifts count in. A private account shows its posts only to followers you approve.
- **Posts:** a record, tier, finished program, or finished workout reaches the feed only when you post it. Nothing is posted automatically. A post shows the snapshot saved at the time you posted.
- **Published programs and workouts:** these are public pages tied to a fixed version, with your username as the author. Saving someone's published workout copies its structure, never their performance values.
- **Member comparison:** two members see each other's shared categories only after one asks and the other accepts. Each side chooses what to show and can end the comparison at any time. Following someone does not grant comparison.

## Storage, security, and service providers

Supabase provides authentication and the hosted database; the Gainora API, hosted on Northflank, enforces authorization and visibility. Both run in the United Kingdom. Transport uses HTTPS. Push alerts are delivered through Expo's push service and the Apple and Google notification services. App updates are downloaded from Expo's update service, which receives the app and device version information it needs to serve the right update, a random identifier for the installation, and the request's IP address. Server error reports and app crash reports may be processed by Sentry. Creating an account, signing in with a password, asking for a password-reset or verification email, and confirming your password before account deletion may each show an anti-bot check from hCaptcha, which processes your IP address and device signals to tell people from automated requests. Verification and password-reset emails are sent through Supabase or an email delivery provider. When a member files a report, our team chat receives an alert naming only the kind of item reported. These providers act on our behalf and are not permitted to use your data for their own purposes.

On-device sessions use platform secure storage. Optional Face ID, Touch ID, or fingerprint app lock is evaluated by the device; Gainora receives only success or failure. If you use Siri or Shortcuts with Gainora, the app answers from your own data on your device; Apple handles the voice request under its own privacy policy. While your iPhone is locked, Siri answers about the workout in progress, what you logged last time on an exercise, and when you last did an exercise, so they work through AirPods mid-set; how a past workout went, your progress and your records need it unlocked. Turn on the app lock to stop all Siri readouts. On iOS 18 and later, your logged workouts, records and exercises are indexed in Spotlight on your device, along with your next planned workout, so you can search them; the index stays on the device, never includes notes, and can be turned off in You → Settings → Siri.

## Retention

Account-linked data is retained while your account is active. Server logs are kept for up to 30 days, crash and error reports for up to 90 days, and database backups are overwritten within 30 days, so data you delete leaves backups within that time. Deleting the account permanently deletes workouts, bodyweight entries, private programs and workouts, community content, comparison partnerships, notification tokens, and derived benchmark and program-summary rows tied to you. Programs and workouts you published, and private ones another member already started, logged or discussed, stay available with no author, and a comment someone replied to is kept as a "deleted" placeholder. Sign-ins that never finish a profile are deleted 30 days after sign-up. When an account suspended for breaking the community rules is deleted, we keep a one-way, keyed fingerprint of its email address and sign-in provider account so it cannot be used to create a new account; the fingerprint cannot be turned back into the address. Aggregates are refreshed without deleted or opted-out contributions. Moderation reports may be retained without your identity for safety and abuse prevention.

## Your controls

- **Export:** You → Settings → Account → Your data prepares a portable JSON copy of your account, training, and community data.
- **Benchmark contribution:** You → Settings → Workout benchmarks lets you opt in or out at any time. Opting out removes your derived values from future aggregate refreshes without disabling personal features.
- **Private account:** You → Settings → Privacy → Private account. Follow requests are behind the bell on Discover, and blocked members are under You → Settings → Blocked members.
- **Comparison requests:** You → Settings → Privacy → Compare requests controls who may ask to compare with you.
- **Notifications:** You → Settings → Notifications.
- **Account deletion in the app:** You → Settings → Account → Delete account permanently deletes account-linked data after confirmation and reauthentication.
- **Account deletion without the app:** email repsearch.app@gmail.com from the account email with the subject “Delete my account.” Verified requests are completed within 30 days. See the [account deletion page](../account-deletion/).
- **Community safety:** posts, comments, programs, workouts, and members can be reported, members can be blocked, and your own posts and comments can be deleted.

## Your rights

You can ask to see the data we hold about you, correct it, delete it, receive a copy, object to a use, or withdraw a consent you gave. The controls above cover most of these; email repsearch.app@gmail.com for anything they do not, and we will answer within 30 days. If you are unhappy with our answer, you can complain to Israel's Privacy Protection Authority, or, if you live in the European Union or the United Kingdom, to the data protection authority where you live.

## Where your data is processed

Your data is stored in the United Kingdom (Supabase and Northflank). Sentry, hCaptcha and Expo, named above, may process limited data in the United States under their standard data-protection terms, including the European Commission's standard contractual clauses where they apply. Israel and the United Kingdom are both recognised by the European Union as giving adequate protection to personal data.

## Not medical advice

Gainora is a training log and comparison tool. It does not provide medical advice, diagnosis, or treatment. See the [health and safety disclaimer](../disclaimer/).

## Adults only

Gainora is for adults aged 18 or older. Registration requires a date of birth showing you are 18 or older. You can correct it later but not remove it.

## Contact

Privacy, moderation, and data requests: repsearch.app@gmail.com

## Changes

We will update this page and its date when this policy changes.
