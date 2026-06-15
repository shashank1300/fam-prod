# Draft PRD: Fam Spend Analytics and Support Infrastructure

*Last Updated: June 2026*

## The Problem

No major UPI app in India tells you where your money goes. PhonePe shows a transaction list. Google Pay has a rough "Insights" tab that buckets payments by merchant code. Paytm does month-on-month totals. None of them answer the question every 20-year-old asks on the 25th of the month: "Why am I broke?"

The data exists. Every UPI transaction carries a timestamp, amount, and merchant name. But the apps that process billions of these transactions every day do nothing useful with them. Users who care enough to track spending end up exporting CSVs and building their own spreadsheets, or using third-party tools like Finn Lens that generate a "UPI Wrapped" from statement dumps. The fact that community-built workarounds exist for something this basic is a product indictment of every major UPI app.

Meanwhile, the support experience for a new user hitting a failed payment is equally empty. Fam's current system runs on email tickets and 5-to-7-day resolution timelines. A single stuck payment in the first week of use will send a new adult user back to Google Pay permanently. No amount of spend analytics matters if the user does not trust the app with their money.

This PRD covers the two product surfaces that determine whether a new adult user stays or leaves: **spend intelligence** and **support infrastructure**.

## The Core Idea: Tag at Payment Time

Every UPI transaction has a description field. It is the free-text "note" or "remarks" that travels with the payment and shows up in bank statements. Today, most users leave it blank or type something like "food" or "rent." It is wasted real estate.

Fam can turn this field into a structured category selector. Before the user hits "Pay," a compact dropdown appears in the payment description area. One tap to select: Food, Transport, Shopping, Bills, Entertainment, Transfers, Savings. The selected category gets written into the UPI transaction note as a machine-readable tag alongside any custom message the user types.

This is not a gimmick. It solves three problems at once:

1. **Instant categorization with zero ML.** The user tells you what the payment is for at the moment they know best: right when they are making it. No post-hoc guessing from noisy merchant strings. No ML model that confuses "SBX*STARBUCKS MOBILE" with a mobile recharge.

2. **Bank statement portability.** Because the category tag lives in the UPI transaction note, it follows the payment everywhere. It shows up in the user's bank statement, in any other UPI app that reads the note field, and in any CSV export. Fam's categorization is not locked inside Fam. That is a trust signal: "We are not trapping your data. We are enriching it."

3. **Training data for the ML model.** Every tagged transaction is a labeled data point. Over time, Fam builds a high-quality, user-verified training dataset for its auto-categorization engine. The ML model starts as a fallback for untagged transactions and gets better with every payment the user tags. This is a flywheel: more tags, better model, fewer tags needed, better experience.

The design principle is: capture intent when it is fresh, not when it is stale. Asking a user to categorize 50 transactions at the end of the month is a chore nobody completes. Asking them to tap one chip before they pay is a habit that builds itself.

![image1.png](public/image1.png)

## What We Build

### A. Spend Analytics

**Auto-categorization engine.** An ML model that assigns a category to every UPI transaction within 2 seconds of completion. It uses merchant name, amount, time of day, and historical patterns as features. Starting accuracy target: 80% in the first month, improving to 90%+ with user corrections. The model handles the mess of real UPI strings: truncated names, gateway prefixes, inconsistent formatting. It runs as a fallback for transactions where the user did not manually tag a category at payment time.

**Tag at payment time.** The centerpiece feature. A category dropdown on the payment screen that writes the selected category into the UPI transaction note. One tap, under a second, never blocks the payment flow. If the user skips the tag, the ML model assigns one silently. If the user tags, that label overrides the model and trains it simultaneously.

**Monthly spending dashboard.** Total spend, category breakdown as a visual chart, top 5 merchants by amount, and month-on-month comparisons ("You spent 23% more on food delivery than last month"). Accessible from the home screen in one tap. Shareable as a clean summary card that strips sensitive details, designed to be screenshotted and sent to friends. That screenshot is a free acquisition channel.

**Weekly review.** A dismissable weekly prompt for power users to review low-confidence or untagged transactions in bulk. Swipe to reassign categories. Every correction feeds the per-user ML layer. Most users will never touch this. The ones who do will have near-perfect analytics within a month.

![image2.png](public/image2.png)


### B. Support Infrastructure

A new adult user's trust in Fam lives or dies in the first failed payment. The current email-and-ticket system is not built for this moment.

**Transaction-linked support.** Every transaction screen gets a "Need help?" entry point that opens a guided flow with all metadata pre-loaded: amount, time, UTR, merchant, status. The system presents the most likely issue type and routes to resolution. No "describe your issue" form as the first step. If Google Pay can do this, Fam must.

**UDIR refund tracking.** For failed or pending transactions, a real-time status bar: "Reported to bank" → "Bank processing" → "Refund initiated" → "Money back." Pulls from NPCI's UDIR APIs and partner bank webhooks. Auto-reversal for standard network timeouts within T+1 per NPCI mandate. If resolution exceeds the expected timeline, notify the user proactively with an updated ETA.

**Empathetic UX copy.** Every error state gets rewritten. Not "Transaction failed" but "The bank took a bit too long to respond. Your money has not left your account. Try again in a few minutes." A widely cited fintech UX study showed that empathetic post-failure copy reduced helpdesk call volume by over 11%. The copy must be localized into Hindi, Tamil, Telugu, and Kannada.

**Escalation matrix.** Published clearly in-app: Level 1 in-app chat (under 4 hours), Level 2 grievance form (15 days), Level 3 Nodal Officer with public contact details, Level 4 RBI Ombudsman. If a deadline is missed, the app suggests the next step proactively. Transparency is a trust signal.

![image3.png](public/image3.png)

## Prioritization

Support hygiene is P0. A single bad support experience kills acquisition permanently. The auto-categorization engine is P0 because every analytics feature depends on it. Everything else layers on top.

| Feature | Priority | Rationale |
|---|---|---|
| Transaction-linked support | P0 | Trust prerequisite. Cannot acquire users without it. |
| UDIR refund tracking | P0 | Failed payments are the #1 churn driver for new users. |
| Empathetic UX copy | P0 | Low effort, high impact. Rewriting error strings is cheap and measurable. |
| Auto-categorization engine | P0 | Foundation for all analytics features. |
| Tag at payment time | P1 | Core differentiator and ML training flywheel. Depends on A1 being ready. |
| Monthly spending dashboard | P1 | The feature users actually see and share. Primary acquisition surface. |
| Escalation matrix | P1 | Trust signal. Low effort to publish. |
| Weekly batch review | P2 | Power user feature. Small audience, high value per user. |

## Roadmap

### Phase 1: Trust Foundation (Months 1 to 3)

**Outcome:** A new adult user who hits a failed payment resolves it without leaving the app or sending an email.

Ship transaction-linked support, UDIR refund tracking, empathetic UX copy, and the escalation matrix. Measure success by a 40% drop in support email volume for payment issues and a 15% improvement in first-week retention for new adult users.

### Phase 2: Spend Intelligence (Months 3 to 6)

**Outcome:** A user who has been on Fam for 30 days sees a useful, accurate monthly spending breakdown without any manual work.

Launch the auto-categorization engine, tag-at-payment-time UI, and the monthly spending dashboard. Target: 30%+ of monthly active users view the dashboard at least once. Category accuracy exceeds 85% for users with 30+ transactions.

### Phase 3: Scale and Virality (Months 6 to 9)

**Outcome:** Users tell their friends about Fam because of something the app showed them, not because of a referral bonus.

Ship the weekly batch review, shareable summary cards, and invest in ML model improvements from the accumulated tagged data. Track share-to-install conversions as the north star for organic growth.

## North Star Metric

**Monthly Active Transacting Users (MATU) who engage with at least one non-payment feature per month** — an analytics view, a category tag, a support flow, or a budget check. This rises only when users find value beyond basic UPI transfers, which is the entire thesis.

## Open Questions

- **Tag format in UPI note.** What is the exact syntax? A prefix like `[Food]` before the user's custom message? A structured key-value pair? Needs validation against bank statement parsers to ensure the tag renders cleanly in all major banking apps.
- **Data privacy posture.** On-device ML inference only, or server-side with opt-in? Affects accuracy-vs-privacy tradeoffs. Needs a policy decision.
- **KYC fee.** This PRD assumes the Rs 99 Video KYC fee is eliminated for adult users using the UPI 2.0 direct bank linking flow. If not, onboarding conversion bottlenecks everything downstream.
- **Localization scope.** Starting with 5 languages covers a large share of users. When and how to expand to Bengali, Marathi, Malayalam is a business decision tied to regional growth targets.
