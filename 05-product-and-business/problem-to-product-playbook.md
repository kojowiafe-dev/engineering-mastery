# Problem-to-Product Playbook

The #1 mistake engineers make when starting a business is **building for 6 months in isolation before talking to a single customer**. Flip the order.

---

## Step 1: Problem Discovery (Before Writing Code)

Look for problems that are **Painful, Frequent, Urgent, and Valuable**:
- People are currently stitching together messy spreadsheets, WhatsApp messages, manual copy-pasting, or paying for clunky legacy software.
- Use *The Mom Test* rules in customer interviews:
  - Ask about **their life and past behavior**, not your idea ("Walk me through the last time you had to reconcile supplier invoices...").
  - Ask what they've **already tried or paid for** to solve it.
  - Never ask "Would you use an app that does X?" (people say yes to be polite).

---

## Step 2: Validate Willingness to Pay

Before building a full platform, validate demand:
- Can you solve the problem **manually or semi-manually** for 3–5 early users first (Concierge MVP)?
- Will a customer sign a pilot, join a paid beta, or pre-pay for a clear outcome?
- Define your **Value Equation**: How much time saved, money earned, or risk reduced does your product deliver vs. what you charge? (Aim for 5x–10x ROI for B2B customers.)

---

## Step 3: Scope a Focused Production MVP (2–4 Weeks)

An MVP is **not** buggy garbage—it is a **narrow, rock-solid slice** that solves *one* core workflow end-to-end.

**Include in v1:**
- The single core job-to-be-done executed cleanly and reliably
- Simple auth, billing/payments, error monitoring, and database backups
- Direct feedback channel (in-app button, email, WhatsApp/Slack with early users)

**Cut from v1:**
- Custom admin panels (use direct DB tools or minimal scripts initially)
- Microservices, Kubernetes, multi-region deployments
- Complex permissions matrices, dark mode, or speculative settings

---

## Step 4: Measure What Matters

Track a small, honest weekly scorecard:
1. **Activation:** % of signups who reach the core "aha" outcome in their first session.
2. **Retention:** Do users come back week 2, week 4, and month 3? (Retention is the truest signal of product-market fit.)
3. **Revenue & Unit Economics:** MRR, churn rate, gross margin (critical for AI apps—watch token/compute cost per active user!).
4. **Distribution:** Where did each new customer come from? Double down on one repeatable channel (direct outreach, partnerships, SEO/content, community, integrations).
