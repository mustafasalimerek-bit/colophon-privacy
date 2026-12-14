# 007-colophon-yasal-metinler — Colophon 1.7 legal texts

Branch: `duet/colophon-1-7-legal` (from `main` at ea08f17). Nothing was pushed to `main`; no PR, tag or workflow.
Every changed page now says "last updated" 2026-12-21 (the pages' own date format).

## Changed pages and sections

| Page | Sections changed |
|---|---|
| `index.html` (+ `de/ es/ fr/ it/ pt/index.html`) | Lede; "Outside Fellowship and Sunday Worship, we collect nothing"; "No ads, no tracking" (rename); new "Today's prayer topic" (before Word of the Day); "Word of the Day" (rename); new "Bible first on Android and Verse of the Day first on iOS (optional)" (before Fellowship); Fellowship: intro, age-check bullet, status bullet, "Why", new "Emails to the Erek Studio team" paragraph (after the processor list), account-deletion bullet (rename); "Purchases" (rename) |
| `fellowship-terms.html` (+ `es/ pt/`) | Lede; EULA; "Your Fellowship account" (games sentence); new "Prayer requests" section (`#prayer-requests`, before Moderation); Moderation (report email sentence, rename); "Deleting your account" (rename); "Chat+" section renamed "Colophon Plus" (anchor `#chat-plus` kept), its list, free-use paragraph, payment paragraphs, new "Free trial" paragraph, Pro paragraph, "When … ends"; "Sunday Worship and Confession", "No guarantees", "Limits of liability", "Changes" (rename) |
| `community.html` (+ `es/ pt/`) | They named Chat+ and the 10-a-week limit, so: intro sentence (rename), "On the Prayer Wall" (free weekly request), contact-details rule (rename). Nothing else. |

Not changed: `delete.html` in all six languages (not in the task's file list, but it still says "Chat+"; see open questions).

## New sentences (English)

**Privacy policy**
- Lede: "Colophon also asks that server for today's prayer topic, with no sign-in and no identifier. All three are described below."
- "… Sunday Worship's weekly download and today's prayer topic contact Erek Studio's server, as described below."
- Today's prayer topic: "To show today's prayer topic, Colophon asks Erek Studio's server for the official Colophon prayer topics. The request carries no sign-in and no account or device identifier. Like any connection, it reaches the server with your device's IP address; Erek Studio does not store the IP address with the request."
- Bible first on Android: "Bible first is an optional Android accessibility service. It reads only the package name of the app that comes to the front, never what is on the screen, and it does nothing in other apps. When one of the apps you chose opens during the hours you set, Colophon shows the Verse of the Day first. The apps you choose and your hours stay on your phone: they are excluded from your device's backup and from transfer to another device, and they are never sent to Erek Studio. You can switch Bible first off in Colophon or in Android's settings."
- Verse of the Day first on iOS: "On iOS, Verse of the Day first is an optional action that you add to your own automation in Apple's Shortcuts app. It runs on your device, and its settings are kept in Colophon's own storage on your device. Colophon cannot see which apps you chose in Shortcuts, and nothing is sent to Erek Studio."
- Emails: "Each new prayer request and each new report is sent by email to the Erek Studio team's inbox, so that a person can pray for each request and act on reports. For a prayer request, the email contains the request's text (for an Unspoken request, only "An unspoken request") and its language. For a report, it contains the reason and the reported content. We do not promise a time for any of this."
- Purchases: "… an optional Colophon Plus subscription (called Chat+ before version 1.7) …"; every other "Chat+" became "Colophon Plus".

**Fellowship terms**
- Lede: "… and **Colophon Plus** (called Chat+ before version 1.7), the optional subscription …"
- Account: "… and Colophon Plus is separate from Chat+ in those games."
- Prayer requests: "Everyone in Fellowship can post one prayer request a week for free. With Colophon Plus you can post up to 10 a week." / "Each new prayer request is sent by email to the Erek Studio team's inbox, so that a person can pray for each request. The email contains the request's text (for an Unspoken request, only "An unspoken request") and its language. A person on the Colophon team may tap "I prayed" on requests from the official Colophon account. We don't promise a time for any of this."
- Moderation: "Each new report is also sent by email to the Erek Studio team's inbox, so that a person can act on it; the email contains the reason and the reported content."
- Colophon Plus list: "posting up to 10 prayer requests a week on the Prayer Wall, instead of one free request a week;" / "unlimited messages in the Fellowship room, with no daily quota;"
- Free use: "Reading the Prayer Wall and the room, posting one prayer request a week, commenting, "I prayed" and every safety tool are free for everyone."
- Free trial: "Where the App Store or Google Play offers it, the yearly plan may start with a 7-day free trial. When the trial ends, the subscription renews at the price and for the period shown in the app unless you cancel it at least 24 hours before the end of the trial, in your App Store or Google Play subscription settings."
- Pro: "Colophon Pro doesn't include Colophon Plus or its allowance of up to 10 prayer requests a week."
- Ending: "When Colophon Plus ends, you go back to one free prayer request a week, any daily message limits apply again, …"

**Community rules**
- "Everyone can post one request a week for free, and up to 10 a week with Colophon Plus."

## Checks
- All 18 HTML pages parse with balanced tags (script check).
- No new time promise about prayers. The only new "24 hours" is the trial-cancellation rule.
- No sentence says Colophon blocks apps, on iOS or Android.

## Open questions (owner or lawyer)
1. **Email copies vs. deletion promises.** The policy says prayer requests are deleted from the server after 30 days and that account deletion removes their text at once. The emails in the team inbox are copies that these promises don't cover, and no retention period for them is stated. Decide how long inbox copies are kept and add a sentence.
2. **Email provider not named.** "Who processes it for us" and "Where it goes" list Cloudflare, Apple, Google and Anthropic only. The inbox provider (and any transfer outside the user's country) should be named.
3. **Faith and health data by email.** Prayer requests can hold faith or health details, which the policy processes only on explicit consent. Check whether the in-app consent text covers sending them to the team by email.
4. **Reports: time.** The facts say no time is promised for the emails, but the existing terms still say "We act on reports within 24 hours" and the community rules say "we aim to decide within 24 hours". Left unchanged as instructed; confirm they still fit together.
5. **Alert service.** The existing alert-service bullet says report notes never carry text or names, while the new report email carries the reported content. Both are now stated; confirm the alert service still exists.
6. **Today's prayer topic.** The facts don't say whether it is optional, when it is requested, whether the language or app version is sent, or whether the server is the Cloudflare-hosted one. Only the given facts were written. "Erek Studio does not store it with the request" says nothing about the host's own logs.
7. **Verse of the Day first (iOS) and backups.** The Android settings are stated as excluded from backup; nothing was said about whether the iOS settings are in iCloud Backup.
8. **Google Play accessibility policy.** An accessibility service that is not an accessibility tool needs an in-app prominent disclosure and consent, and a Play Console declaration. The privacy text alone does not meet that.
9. **Email contents.** The text says what the email "contains", without "only". If it also carries a nickname, account ID or request ID, add it.
10. **Localized feature names.** "La Biblia primero", "Versículo del día", "Bibel zuerst", "La Bible d'abord", "Prima la Bibbia", etc. are my translations, with the English name in brackets. Match them to the app's actual UI strings. The email's literal "An unspoken request" is kept in English in every language.
11. **Trial wording.** The "at least 24 hours before the end of the trial" rule is written for both stores, as given. Google Play lets users cancel any time before the trial ends; check this and EU withdrawal rules. The US prices ($3.99 a month, $24.99 a year) were left as they were; confirm they still hold for Colophon Plus.
12. **delete.html** (six languages) still says "Chat+"; it was outside the listed files.
