# Bilingual webpage translator Chrome extension: is Immersive Translate's free tier enough, what do Pro and Max add, and who should skip both? (plans, real costs, refund rules)

Immersive Translate's free tier already does paragraph-by-paragraph bilingual reading on ordinary web pages, standard PDFs, YouTube subtitles and e-books. Pro costs €8.99 a month or €107.88 a year, and the thing you're buying is PDF Pro: scanned files, formulas, tables, image OCR, plus the DeepL Pro and Qwen 3.5 Plus engines. Max costs €16.99 a month or €203.88 a year and adds Gemini 3.1 Pro with a tighter token allowance than Pro.

That's the decision in three sentences. What follows is the full plan table, the limits that live in the docs and the membership terms rather than the sales page, and the cases where paying is a waste of money.

> **Quick pick:** most readers should stay on Free until a scanned PDF or a formula-heavy paper blocks them, then buy **Pro at €8.99/month or €107.88/year**. Max only makes sense if you specifically want Gemini 3.1 Pro output. 👉 [Compare Free, Pro and Max on the official pricing page](https://immersivetranslate.com/pricing?via=3ad3d8)

## All three plans, side by side

Prices are the ones displayed on the official pricing page, which lists them in euros only. A visitor from the US sees no dollar figure, so your card is charged in EUR and your bank sets the rate.

| Plan | What you get | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| **Free** | Bilingual web pages, standard (non-scanned) PDFs, bilingual subtitles on video sites, bilingual e-book export, input-box translation, offline image translation. "Unlimited" is qualified by anti-abuse and fair-use rules | €0 | none | [Start on the free tier](https://immersivetranslate.com/pricing?via=3ad3d8) |
| **Pro** | Everything in Free, plus PDF Pro (scanned PDFs, formula and table recognition, image OCR, paragraph-level bilingual comparison), DeepL Pro and Qwen 3.5 Plus engines, Pro-only features, a token allowance and monthly caps | €8.99/month or €107.88/year | monthly or yearly, auto-renewing | [Get Pro](https://immersivetranslate.com/pricing?via=3ad3d8) |
| **Max** | Pro's engines and PDF Pro, plus the top-tier model line, Gemini 3.1 Pro. The top-tier model carries the smallest monthly token allowance of the engine lines | €16.99/month or €203.88/year | monthly or yearly, auto-renewing | [Get Max](https://immersivetranslate.com/pricing?via=3ad3d8) |

## Where the free tier stops

Free PDF translation covers standard, text-based documents, and multi-column layouts get reflowed into a single column so the bilingual text stays readable. It does not cover scanned pages, formula recognition, table recognition or OCR. Those sit behind PDF Pro, and PDF Pro needs a Pro membership.

That single split decides most purchases. Reading news, documentation, GitHub issues, Reddit threads or subtitled YouTube? Free handles all of it, including the site-specific tuning the extension applies to Google, Twitter, Reddit, YouTube, Facebook, Bloomberg and the Wall Street Journal, and the triple-space input-box translation that turns any text field into a two-way conversation. Working through a scanned contract, an old manual, or a paper where the equations matter? Free will hand you a file it can't parse properly. 👉 [See what PDF Pro adds before you decide](https://immersivetranslate.com/docs/features/pdf?via=3ad3d8)

The paid tiers also meter usage. The pricing page's comparison text lists caps such as 1,000 PDF pages a month, 1,000 minutes a month and 3,000 images a month alongside token allowances, and it does not spell out which cap belongs to which tier. Read your own row on the page rather than the summary line above it.

## The engines, and the awkward part of Max

Pro names DeepL Pro and Qwen 3.5 Plus. Max adds Gemini 3.1 Pro on top of the Pro engines. Max is a quality-per-token trade: the top-tier model line shows a much smaller monthly token allowance than the advanced model line. If you picture Max as "Pro with a bigger bucket", the page says otherwise. It's for people who want the best model on the hardest paragraphs and accept that heavy use will hit the ceiling sooner.

## What it costs over a year

Do the arithmetic on the two named tiers and the yearly column isn't a discount. €107.88 is exactly twelve times €8.99. €203.88 is exactly twelve times €16.99. Paying yearly locks in the rate; it doesn't lower it.

One reading hazard: the page has displayed four different annual figures against two named plans (€107.88, €155.88, €203.88 and €419.88), and only some of them carry a savings note. Match the row to the plan name at checkout instead of assuming the middle number is yours.

Auto-renewal is switched on if you choose it, and the charge lands within 24 hours before your period ends, so the card on file needs room. That's also the window where a failed renewal quietly drops you back to the free tier mid-project.

Refunds are narrowly but clearly defined. Annual subscriptions get an unconditional refund within 72 hours, monthly subscriptions within 24 hours, once. Duplicate charges and verified serious technical defects are covered separately. A subscription you cancel yourself isn't refunded pro rata. 👉 [Check current Pro pricing and start with a monthly plan](https://immersivetranslate.com/pricing?via=3ad3d8)

## Two rules in the membership terms that decide whether you can buy

The membership terms are not the pricing page, and they matter for anyone buying on a company card.

**It's personal and non-commercial.** The subscription is limited to the purchasing account holder, can't be transferred, resold, rented or shared, and can't be used for batch translation, agency or outsourcing work, or anything profit-making. A translator billing clients for translated pages is outside those terms. So is a small team hoping to share one login.

**The model list can change without a refund.** The terms state that advanced models may be added, replaced or removed for technical, partnership or policy reasons, and that this isn't a breach of contract or grounds for a refund. If a specific engine is the entire reason you're buying Max, you're buying access to it today, not a guarantee for the year.

## Immersive Translate vs the similarly named open-source extension and two BYOK tools

The naming here causes real mistakes. Open Immersive Translate is a separate open-source project under AGPL-3.0, not an Immersive Translate product or a cheaper edition of it. Its PDF allowance (first 3 pages free each day, up to 200 pages and 50 MB per file, files deleted within 24 hours) tells you nothing about Immersive Translate's limits, and vice versa.

| Extension | Free option | Where your text goes | Limit that shapes the choice |
| --- | --- | --- | --- |
| **Immersive Translate** | Web pages, standard PDFs, video subtitles, e-books, input box, offline images | Free and paid tiers use the vendor's translation service; your own API keys can be pointed at providers directly | Scanned PDFs, formulas, tables and OCR need Pro |
| **Open Immersive Translate** | Free extension with Microsoft, Google and MyMemory channels; AI tiers use credits on its own site; own DeepL/OpenAI/DeepSeek key supported | Browser direct to the provider on free and own-key channels; its own servers for AI credits and PDFs | 3 PDF pages per day free, 200 pages/50 MB per file |
| **TranWords** | Free extension, 9 built-in providers, any OpenAI-compatible gateway, adjustable prompts and batching | Straight from your browser to whichever service you configured; keys stored encrypted locally | No PDF, EPUB, subtitles or OCR at all, and no translation capacity of its own |
| **Blab Translation** | Free, defaults to Chrome's on-device translator | On-device by default; your own AI endpoint if you add a key; the vendor's servers on its subscription engine | Subscription engine price isn't published; 300 PDF pages a month free via its web app after sign-in |

TranWords is the interesting one for technical readers. The extension costs nothing and never will, because it doesn't pay for translation. You supply a key and pay the model provider by usage, which for someone already holding an OpenAI or DeepSeek key can mean a marginal cost near zero. What you give up is everything file-shaped.

## Who shouldn't pay for Immersive Translate

- **Occasional readers.** If your use is a few English articles a week with no PDFs, the free tier covers it and Pro's engines won't be visible in the output.
- **Anyone with an LLM API key who mostly reads docs, GitHub and forums.** A bring-your-own-key extension bills you tokens instead of a subscription.
- **Privacy-first readers handling confidential text.** Chrome's built-in on-device translator, used by default in Blab Translation, keeps the text on your machine; vendor-server engines don't.
- **Teams and agencies.** The terms rule out shared accounts and client work, so budget per person and check the use case fits before buying seats.
- **Anyone who needs a long list of target languages or very large PDFs.** That's where the open-source project's 199 languages and 200-page ceiling are the better fit, name confusion notwithstanding.

## Three questions buyers actually ask

**Do I need Pro for PDFs?** Only for complex ones. Standard text PDFs translate on the free tier; scanned pages, formulas, tables, OCR and paragraph-level bilingual comparison need PDF Pro.

**Can I share a Pro plan with a colleague?** No. One account, one holder, personal non-commercial use.

**Will next year cost the same?** The listed yearly price is twelve times the monthly price with no discount built in, and the model catalogue can change without refund rights. Renewal is automatic unless you cancel before the 24-hour pre-expiry charge.

## The decision rule

Stay on **Free** if you read web pages, ordinary PDFs and subtitled video. Buy **Pro** the moment a scanned document, a formula or a table shows up in your reading, or when you want DeepL Pro and Qwen 3.5 Plus doing the work: €8.99 a month, €107.88 a year. Buy **Max** only if Gemini 3.1 Pro is the specific output you're after and you can live with the smaller token allowance.

Before you pay, confirm three things on the page: that the row you're clicking matches the plan name (the annual column has been confusing), that you're fine being charged in euros, and that you'll know within 72 hours (annual) or 24 hours (monthly) whether it works for you, because the unconditional refund is a one-time window.

👉 [Open the pricing page and choose Free, Pro or Max](https://immersivetranslate.com/pricing?via=3ad3d8)
