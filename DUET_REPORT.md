# 021-colophon-18-legal-store, Part A: Colophon 1.8 legal pages

Branch: `duet/colophon-1-8-legal`, from `duet/colophon-1-7-legal` at 4ed4548.
Nothing was pushed to `main` (which publishes the site); no PR, merge, tag,
release or workflow; nothing under `.github/`. The 1.7 report that was in this
file is in the history at 4ed4548.

Two things were added, as the task asks: Bible Guide (the optional AI that
answers from Scripture) and the iPhone setup steps for Bible first, which
Colophon may download from this website (`bible-first-ios-guide.json`).
Everything already on the pages was kept. Every changed page says "last
updated" 2026-12-15.

## Changed files

| File | What changed |
|---|---|
| `index.html`, `es/index.html`, `pt/index.html`, `de/index.html`, `fr/index.html`, `it/index.html` (privacy policy) | Date 2026-12-15. Lede: one sentence on Bible Guide (optional AI; questions go through Colophon's AI gateway to Anthropic, only after consent). Heading "Outside Fellowship, Sunday Worship and Bible Guide, we collect nothing", and a sentence there naming the setup-steps download and Bible Guide. New paragraph "Setup steps on iPhone" after the iOS Bible first paragraph: the app may download `bible-first-ios-guide.json` from this website so the steps can follow iOS changes; no personal data in the request; GitHub, as the host, may log the IP address. New section `#bible-guide` "Bible Guide (optional)", before Fellowship: what it is and consent (withdraw in Settings, which deletes the conversations on the device); what is sent (question, up to the last 8 messages, a verse reference if attached, app language, short id of the Bible translation; no name, email or account; to the gateway run by Erek Studio on Cloudflare, and to Anthropic writing with Claude as service provider under its commercial API terms); what the gateway keeps (no questions or answers; an answer count per anonymous installation for the 3 free answers a day and Colophon Plus; content-free logs); against abuse (App Attest on iPhone, Play Integrity on Android, a random installation id; Colophon Plus purchase proof checked with Apple or Google); reporting an answer (question, answer, reason and anonymous installation id to Erek Studio, kept 90 days, then deleted); on the device (saved only there; left out of Colophon's backup files and exports); faith-related content (explicit consent, GDPR art. 9(2)(a) in the EU, withdrawable). Children's sentence names Bible Guide; the controller sentence now covers Fellowship and Bible Guide. |
| `fellowship-terms.html`, `es/fellowship-terms.html`, `pt/fellowship-terms.html` | Date 2026-12-15. Lede: one sentence linking `#bible-guide`. Colophon Plus list: new item "more Bible Guide answers a day than the 3 free ones". New section `#bible-guide` "Bible Guide", before "No guarantees": optional AI, consent before the first question, withdraw in Settings, 3 free answers a day and more with Colophon Plus, link to the privacy policy's section, answers written by an AI that can be wrong (read with discernment), not a priest or pastor, no sacraments, nothing medical, legal or financial. |

The six privacy pages say the same thing: each has one `#bible-guide`
section, one mention of `bible-first-ios-guide.json`, the date 2026-12-15 and
the art. 9(2)(a) basis in the same places. All 18 HTML pages pass a tag-balance
check (no unclosed or stray tags).

Names used, from the app's ARB files: Bible Guide, Guía bíblica, Guia bíblico,
Bibel-Guide, Guide biblique, Guida biblica; Settings is Ajustes,
Configurações, Einstellungen, Paramètres, Impostazioni.

## Open questions for the owner

1. **Date.** The pages say 2026-12-15 (today). The 1.7 branch used 2026-12-21.
   Set the date you will publish on.
2. **`bible-first-ios-guide.json` is not on this site yet.** The app fetches it
   from `…/colophon-privacy/bible-first-ios-guide.json`; the policy now says it
   may. Add the file before 1.8 ships, or the app falls back to its built-in
   steps.
3. **In-app consent and the policy.** The app's consent text says "Colophon's
   servers do not keep your messages" (task 018's note). The policy says the
   gateway keeps no questions or answers but does keep content-free logs and
   an answer count, and that a reported answer is kept 90 days. The app's
   sentence goes on to name the report case, so it is close, but it is
   absolute. The consent text also says "the last few messages" (the policy
   says up to 8) and does not name the translation id, the installation id,
   App Attest / Play Integrity or the purchase check. Should the consent text
   change to match?
4. **Backups.** Guide history lives in `user.db` on the device. The policy
   says it is left out of Colophon's own backup files and exports; it does not
   say whether iCloud or Android device backups include it. Please confirm.
5. **Transfers and bases.** The "Where it goes" section covers the US transfer
   for Fellowship's AI check, not explicitly Bible Guide; no LGPD basis is
   named for Brazil; no age limit is stated for Bible Guide.
6. **Children's sentence.** It still says the Bible tools collect no data and
   names Bible Guide separately; read it once in context.
7. **iPad.** App Attest is stated "on iPhone", as the facts given. If iPad
   uses it too, say "on iPhone and iPad".
8. **Terms.** The Colophon Plus list now includes more Guide answers; the
   Fellowship terms' prices were not touched.
9. **Heading.** The iOS section heading is still "Verse of the Day first on
   iOS", while the app calls the feature Bible first on iPhone.
