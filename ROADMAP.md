# Roadmap — Démarches Utiles

The single list of what's planned for this project: recurring checks, pending fixes, and future projects or ideas we want to achieve.
`CONTEXT.md` describes the project as it is now. This file describes where it's going.

**How to use it**
- Add a new item under the right heading, with the date you added it (`added AAAA-MM-JJ`).
- When an item is done, move it to **✅ Done** with the date and the PR link. Don't delete it.
- Ideas don't need a source yet. Facts do once they go into `index.html` (see the rules in `CONTEXT.md` §5).

---

## 🔁 Recurring checks

- **AI Marketplace: check ai.mmsp.gov.ma for newly released AI solutions/models.** *(added 2026-12-18)*
  - **Automated:** a scheduled task runs on the 1st of every month at 09:34 (Morocco time). It opens a PR only if something changed.
  - **Manual steps:** the site is a JavaScript app, so render it in headless Chromium/Playwright (a plain fetch returns almost no text). Compare it with the AI Marketplace block in `#portails`. Move any "Bientôt disponible" item that now has an "Accéder à la solution" link into *Solutions disponibles*, with its URL in both the list and the links-row. Add any brand-new entries. Bump the "état au JJ/MM/AAAA" date in both the French text and its `data-ary`.
  - **Last checked:** 2026-12-18. 4 live, 5 coming soon.

## 🛠️ Pending fixes & verifications

1. **Darija proofread.** Have a native speaker proofread the `data-ary` translations. The AI assistant wrote them, mirroring the file's existing vocabulary, and nobody has verified them.
2. **`#epargne`: under-18 eligibility.** Verify the youth savings account details (the legal-guardian angle) against an official source.
3. **`#mariage`: Adoul fees.** The fee is deliberately vague ("variable, vérifier au tribunal") because the sourced figures conflicted. A consulate/MRE-context page quoted €200–500, which likely bundles translation and apostille costs rather than being a domestic Adoul honorarium. Replace it only if a clean domestic source turns up.
4. **`#portails`: Daam Sakane / E-Blagh.** Re-check these facts against the live sites once they stop returning 503 to fetch tools.

## 💡 Future projects & ideas

- **Archive the passeport.ma legal-text PDFs** as backup copies, the way the alhalalmadania ones were archived in `assets/alhalalmadania/`.
- *(Add your next idea here.)*

## ✅ Done

- 2026-12-18: Added the AI Marketplace (ai.mmsp.gov.ma) to `#portails`. [PR #16](https://github.com/achma-learning/useful-stuffs/pull/16)
