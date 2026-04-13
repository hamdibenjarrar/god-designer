# Monetization & Stripe UX Reference — GOD DESIGNER

## Pricing Page Laws

1. **3 tiers max** — Free · Pro · Enterprise. More = paralysis.
2. **Visual hierarchy** — highlight middle tier (most profitable conversion)
3. **Price anchor** — show expensive tier first to make Pro look reasonable
4. **Annual billing toggle** — ON by default, show exact savings ("Save $48/yr")
5. **Deciding feature at TOP** of comparison table — not buried
6. **CTA hierarchy** — primary on Pro, secondary on Free, ghost on Enterprise
7. **Social proof on the page** — specific numbers near CTA
8. **FAQ section** — address: cancel anytime, refund policy, data portability, what happens on downgrade

## Stripe Integration Patterns

### MVP: Payment Links (no code, instant)
```
mcp__1de3daf5__create_product → { name, description, images }
mcp__1de3daf5__create_price → { product, unit_amount, currency, recurring: { interval: 'month' } }
mcp__1de3daf5__create_payment_link → { line_items: [{ price, quantity: 1 }] }
→ Share link immediately — no checkout code needed
```

### Full Integration: Checkout Sessions
```typescript
// pages/api/checkout.ts
const session = await stripe.checkout.sessions.create({
  mode: 'subscription',
  payment_method_types: ['card'],
  line_items: [{ price: priceId, quantity: 1 }],
  success_url: `${baseUrl}/dashboard?session_id={CHECKOUT_SESSION_ID}`,
  cancel_url: `${baseUrl}/pricing`,
  metadata: { userId, planId }
});
return res.json({ url: session.url });
```

### Webhook Handler (Supabase Edge Function)
```typescript
// supabase/functions/stripe-webhook/index.ts
const sig = req.headers.get('stripe-signature')!;
const event = stripe.webhooks.constructEvent(await req.text(), sig, Deno.env.get('STRIPE_WEBHOOK_SECRET')!);

switch (event.type) {
  case 'checkout.session.completed':
    // Grant access in Supabase
    await supabase.from('subscriptions').upsert({
      user_id: event.data.object.metadata.userId,
      stripe_customer_id: event.data.object.customer,
      plan: event.data.object.metadata.planId,
      status: 'active'
    });
    break;
  case 'customer.subscription.deleted':
    // Revoke access
    await supabase.from('subscriptions').update({ status: 'cancelled' })
      .eq('stripe_customer_id', event.data.object.customer);
    break;
}
```

### Access Control (Supabase RLS)
```sql
-- Row Level Security: only active subscribers see course content
CREATE POLICY "Active subscribers can view courses"
ON courses FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM subscriptions
    WHERE user_id = auth.uid()
    AND status = 'active'
  )
);
```

## MYNTHISM Tier Design

| | Free | Student | Pro | Institute |
|--|------|---------|-----|-----------|
| **Price** | $0 | ~$9/mo | ~$19/mo | Custom |
| **Courses** | 3 intro | All | All | All |
| **Council chat** | — | 50 msg/day | Unlimited | Unlimited |
| **Certificate** | Watermarked | Full | Full | Co-branded |
| **AI tutoring** | — | — | ✓ | ✓ |
| **API access** | — | — | ✓ | ✓ |
| **Seats** | 1 | 1 | 1 | Bulk |

## Checkout UX Design Rules

1. **Progress indicator** on multi-step checkout (Step 1 of 2, not full form)
2. **Trust signals** above payment form: SSL badge, "Cancel anytime", money-back guarantee
3. **Order summary** always visible (right column desktop, above form mobile)
4. **Error states**: field-level, specific ("Card number must be 16 digits" not "Invalid input")
5. **Success page**: confirm what was purchased, next action CTA ("Go to Dashboard"), receipt email notice
6. **Mobile**: single-column, large touch targets, Apple Pay / Google Pay if possible

## Revenue Projections (Conservative)
| Users | MRR | Notes |
|-------|-----|-------|
| 10 | ~$90 | Beta users, personal network |
| 50 | ~$450 | Social + GOMYCODE network |
| 200 | ~$1,800 | SEO + referral |
| 500 | ~$4,500 | MENA expansion |
| Break-even (solo) | ~$900 | ~100 Student subs |
