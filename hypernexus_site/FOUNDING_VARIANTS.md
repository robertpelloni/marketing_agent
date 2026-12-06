# Founding-Construct — Ready-to-Swap Variants

> **Status: awaiting Robert's call** (keep or cut the $200 founding upsell).
> The pricing NUMBERS are settled (docs/PRICING.md, Oct-25, owner-confirmed:
> $1.99/team 14-day trial → $5/seat/mo; the founding upsell is the third funnel
> step). This file makes either call a **single mechanical pass** — no re-editing
> copy under pressure. One consensus leg (2026-12-06) recommended cutting it
> ("one ask too many at checkout while the funnel converts zero"); the
> owner-confirmed PRICING.md includes it. Robert decides.

## Current live source (verified anchors, 2026-12-06)

| File | Lines | What |
|---|---|---|
| `pricing.html` | 9 | meta description mentions "Founding teams: $200 one-time locks $5/seat for 12 months." |
| `pricing.html` | 407 | terms line: "Founding teams: $200 one-time, non-refundable — locks $5/seat/month for 12 months." |
| `pricing.html` | 439–441 | the `pricing-founding` checkbox block |
| `pricing.html` | 451–461 | JS reads the checkbox → `plan: founding ? "founding" : "trial"` |
| `checkout.html` | 208–210 | the `founding` checkbox block |
| `checkout.html` | 244–245 | URL pre-check (`?founding=1` / `?plan=founding` auto-checks the box) |
| `checkout.html` | 253, 267, 269 | JS reads checkbox → `plan`/`founding` fields |
| `index.html` | 1536 | `founding:false` hardcoded in the mega-buy — **no change needed either way** |

---

## Variant A — KEEP (PRICING.md as written)

No code changes. Optional polish only (both non-blocking):

- Add one benefit line next to the checkbox so the upsell *sells itself*:
  `Includes: 12-month rate lock + feedback sessions + feature voting + named
  case-study credit (after proof).`
- Consider surfacing the checkbox state in the URL on the pricing page
  (`?founding=1` deep-link parity with checkout) — checkout already supports it.

## Variant B — CUT (consensus recommendation)

One mechanical pass over the two files:

1. **`pricing.html`**
   - L9 meta: drop the sentence "Founding teams: $200 one-time locks $5/seat for 12 months."
   - L407: delete the terms line.
   - L439–441: delete the whole `<label for="pricing-founding">…</label>` block.
   - L451–461 JS: remove `foundingEl`/`founding`; hardcode `plan: "trial"` and
     drop the `founding:` request field.
2. **`checkout.html`**
   - L208–210: delete the `<label for="founding">…</label>` block.
   - L244–245: delete the URL pre-check block.
   - L253/267/269: remove `founding`; hardcode `plan: 'trial'`, drop the
     `founding:` field.
3. **Backend sanity** (kernel billing route): the API accepts `plan:"founding"`.
   Leave the capability in place (harmless, may return for a future founder
   program) — just stop offering it in the UI. If a clean removal is preferred
   later, it is a separate kernel change with its own tests.
4. **Verify** (post-edit): `grep -ri founding *.html` in this dir returns only
   `FOUNDING_VARIANTS.md` itself; run the checkout flow once to confirm the
   trial path posts `plan:"trial"` end-to-end.

## Whichever way it goes

- The trial path (`$1.99 → $5/seat/mo`) is identical in both variants — that
  copy is already live-source-consistent after the 2026-12-06 surgery.
- Update `docs/PRICING.md` (its funnel line) + `TODO.md` + this file's header
  in the same commit that applies the variant, and note the decision date.
