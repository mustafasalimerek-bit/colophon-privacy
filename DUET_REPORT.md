# 026, Part A: what the gateway keeps against abuse

Branch `duet/colophon-1-8-legal`, continued from 624d5e2. Nothing pushed to `main`; no PR, merge, tag, release or workflow; nothing under `.github/`.

## Changed files

| File | Change |
|---|---|
| `index.html` | Bible Guide, "Against abuse": after the sentence about the random installation identifier, the owner's sentence on what the gateway keeps (the identifier with a one-way value derived from the App Attest or Play Integrity check, and the day and month answer counts; none hold a question or an answer). |
| `es/index.html` | The same, in Spanish ("pasarela", tú). |
| `pt/index.html` | The same, in Brazilian Portuguese (você). |
| `fr/index.html` | The same, in French ("passerelle", vous). |
| `de/index.html` | The same, in German (du). |
| `it/index.html` | The same, in Italian (tu). |
| `DUET_REPORT.md` | This report; the 020 report follows unchanged. |

Not changed, as the owner said: the Word of the Day widget paragraph ("Without Pro it receives only the headword …" is true again, because Part B moves the Greek or Hebrew word back behind Pro), the setup-steps paragraph and the "names that transfer too" wording.

Checks: each page's tags balance (a script parse of all six pages), and the new sentences sit inside the existing `<p>` of "Against abuse".

## Open questions

None.

---

# 020, Part A: Colophon 1.8 legal pages, owner's answers to 021

Branch: `duet/colophon-1-8-legal`, continued from d718fce (task 021). The 021
report is in the history at d718fce. Nothing was pushed to `main` (which
publishes the site); no PR, merge, tag, release or workflow; nothing under
`.github/`.

## What changed, file by file

The six privacy pages (`index.html`, `es/index.html`, `pt/index.html`,
`de/index.html`, `fr/index.html`, `it/index.html`) got the same six changes,
in each page's own wording. The feature and button names are the app's own,
from its ARB files at release/1.8 033836e (Shortcuts action
`bibleFirstVerseTitle`, "Shortcuts last ran it" `bibleFirstIosWorking`,
consent button `guideConsentAgree`).

| # | Section | Change |
|---|---|---|
| 1 | Bible Guide, "What is sent, and to whom" | "your question, up to the last 8 messages of that conversation" is now "your question and up to 7 earlier messages of that conversation" (es "y hasta 7 mensajes anteriores", pt "e até 7 mensagens anteriores", de "und bis zu 7 vorherige Nachrichten", fr "et jusqu’à 7 messages précédents", it "e fino a 7 messaggi precedenti"). |
| 2 | iPad | "Apple App Attest on iPhone" is now "on iPhone and iPad". The setup-steps paragraph heading is now "Setup steps on iPhone and iPad", and the sentence in "Outside Fellowship, Sunday Worship and Bible Guide, we collect nothing" that mentions the setup steps now starts "On iPhone and iPad". (The lede itself never mentioned App Attest or the setup steps; I read "the lede sentence that mentions it" as that sentence, the first one on the page that does.) |
| 3 | Bible Guide, "On your device" | Added: "Your device’s own backup (iCloud Backup on iPhone and iPad, Android’s backup to your Google account), if you have it switched on, may include them." Each language reuses the device-backup wording its page already has for notes. Colophon's own backup files and exports still leave them out. |
| 4 | Bible Guide, "Faith-related content" | "(in the EU, GDPR art. 9(2)(a))" is now "(GDPR art. 9(2)(a); LGPD art. 11, I)", as in the rights section. |
| 5 | Your rights, "Where it goes" | The transfer sentence now names Fellowship's AI check and adds Bible Guide: the questions go to Anthropic in the United States on the basis of the explicit consent given before the first question, which names that transfer too (GDPR art. 49(1)(a); LGPD art. 33, VIII). The risk sentence covers both. "Don’t tick the box" became "don’t tick the box in Fellowship or tap “I agree” in Bible Guide", because Bible Guide's consent is a button, not a box. |
| 6 | Bible first | Heading is now "Bible first (optional)" (Bible first (opcional) / (facultatif) / (facoltativo)). The iOS paragraph starts "Bible first on iPhone and iPad" and says Bible first works through an optional action, Verse of the Day first, in Shortcuts; "Verse of the Day first" now appears only as the action's name. Added: the time the action last ran is kept in Colophon's storage on the device, and the app uses it to show "Shortcuts last ran it …"; nothing is sent. The iOS text calls it neither a lock nor anything that stops an app. The Android paragraph is unchanged. |

Not changed, as the owner answered: the date stays 2026-12-15;
`bible-first-ios-guide.json` is not added (the app shows its built-in steps on
404); the children's sentence and the terms' prices are as they were. The
setup-steps paragraph still says the app "may" download the file, which stays
true when it is absent.

French follows the page's own typography (no-break space before ";" in legal
citations and inside « »).

## Checks

- Every replacement was applied exactly once per page (a script that stops on
  zero or two matches).
- All 18 HTML pages pass a tag-balance check (no unclosed or stray tags).
- No page still says "last 8 messages", "App Attest on iPhone," or "Verse of the
  Day first on iOS".

## Open questions for the owner

1. **"Setup steps on iPhone and iPad."** This paragraph says the app may
   download `bible-first-ios-guide.json` from this site. With no file, the
   request still happens and gets a 404, so the GitHub IP-log sentence stays
   accurate. Keep the paragraph as it is?
2. **"Where it goes" wording.** I wrote that Bible Guide's consent "names that
   transfer too", because the consent text says "Anthropic, in the United
   States". Please read the five translations of that sentence once.
