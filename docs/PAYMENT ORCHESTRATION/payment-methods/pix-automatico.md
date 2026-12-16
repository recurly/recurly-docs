---
title: Pix and Pix Automático
excerpt: >-
  Accept Pix or Pix Automático payments on Recurly via Ebanx for recurring
  subscription sign-ups or line item purchases in Brazil — with QR code–based
  enrollment, automatic retries, and bank app cancellation support.
deprecated: false
hidden: false
metadata:
  robots: index
---
<div class="rp-page">
  <div class="rp-overview">Pix and Pix Automático are Brazil's recurring and one-time payment features within the PIX instant payment network, enabling automatic, scheduled debits from customers' bank accounts and instant one time purchases. Recurly supports Pix Automático via Ebanx for subscription sign-ups and one-time transactions via Pix.</div>
  <div class="rp-plan"><i class="fa-solid fa-key" aria-hidden="true"></i> Available on all Recurly plans</div>
  <div class="rp-toc">
    <a class="rp-toc-pill" href="#definition"><span class="rp-toc-num">1</span>Definition</a>
    <a class="rp-toc-pill" href="#key-details"><span class="rp-toc-num">2</span>Key details</a>
    <a class="rp-toc-pill" href="#faqs"><span class="rp-toc-num">3</span>FAQs</a>
  </div>
</div>

### Prerequisites

<ul class="rp-list">
  <li>An <a href="https://docs.recurly.com/recurly-subscriptions/docs/ebanx-gateway#/" target="_blank">Ebanx</a> gateway connection.</li>
  <li>Ability to work with APIs and render QR codes — Base64 encoding knowledge is required.</li>
  <li>If you are using the one time Pix variant, have Recurly Support enable access to the Feature Flag: Enable store_billing_info on purchase requests.</li>
  <li>BRL currency support on your site.</li>
</ul>

### Limitations

<ul class="rp-list">
  <li>BRL is the only supported currency.</li>
  <li>Merchant Initiated One-time transactions and force collections are not supported — only subscription sign-ups, automatic renewals on Pix Automatico, and One time Customer Initiated charges on Pix. Pix does not store billing info by design, so customers making one time purchases cannot use billing info to reference stored details.</li>
  <li><strong>Renewal date must remain fixed</strong> — Flexible schedules, net terms, and renewal date modifications are not supported. PIX requires the renewal date to stay consistent with the original sign-up, with no more than one successful transaction per billing period. Changing renewal dates without a new sign-up will cause renewals to fail.</li>
  <li><strong>No manual or forced trial conversion</strong> — PIX requires a static start date for the first renewal based on plan data. Conversion attempts before this date will fail.</li>
  <li><strong>Supported billing frequencies</strong> — PIX subscriptions must use one of: Weekly, Monthly, Quarterly, Half-yearly, or Yearly — or their equivalent day-based values (7 days, 30 days, every 4 weeks, every 3 months, every 180 days, etc.). Schedules outside this pattern return a validation error and the sign-up will fail.</li>
  <li>The following features are not supported: invoice/calendar aggregation, parent/child accounts, proration during subscription upgrades or changes, and funds verification/wallet payment instrument visibility.</li>
  <li>100% coupons during signup are not supported — e-mandate creation is required for this payment method. Use a free trial instead. Standard coupons are supported.</li>
</ul>

# Definition

<div class="rp-definition">Pix Automático is a recurring payment feature within Brazil's PIX instant payment system. It allows customers to authorize automatic, scheduled payments from their bank accounts for subscriptions without needing to act manually on each renewal — functioning like a direct debit but processed through PIX's instant network. Signup requires rendering an on-page QR code using a Base64 value returned in the initial API response.</div>

<div class="rp-definition">Pix, in comparison, is Brazil's instant payment system for easy one time ecommerce purchases. It allows customers to authorize instant payments from their bank accounts for ecommerce purchases processed through PIX's instant network. Pix line item charges require authentication via QR code for every purchase.</div>

# Key details

<div class="rp-card">

### Use cases

**Recurring subscriptions** — Pix Automático supports subscription sign-ups and automatic renewals for Brazilian customers using their bank account.

**QR code enrollment** — Customers authorize the recurring mandate by scanning a QR code at checkout, completing enrollment through their banking app on mobile or desktop.

**One-Time purchases&#x20;**— Pix supports instant bank payments for line item charges. Customers must enter checkout flow for every purchases when using Pix so they can authenticate via QR code. One-click, "on-file" Pix is not supported.

</div>

## Supported features

- **Subscription sign-ups** — Customers authorize subscriptions via QR code.
  - **Journey 2** is supported for trial subscriptions.
  - **Journey 3** is supported for subscriptions with an immediate payment amount due.
- **One Time purchases --&#x20;**&#x43;ustomers authorize one time payments via QR code.
  - **Journey 4** is supported only for one time payments. We do not support booking / post-subscription offers.&#x20;
- **Mobile and desktop support** — Supports transaction flows on both mobile and desktop.
- **Compliant retries** — Retries occur automatically within the current billing period, per PIX requirements. See the <a href="https://docs.recurly.com/recurly-subscriptions/docs/static-retries#/specialized-retry-strategies" target="_blank">Static Retries documentation</a> for details. No additional configuration is required.

## Customer bank interactions

Customers can cancel or modify their subscription from within their banking app:

- **Pending payment cancellation** — Customers have 2 full days before the official processing date to cancel a pending Pix transaction. When this occurs, Recurly consumes a webhook and marks the scheduled transaction as declined. You can then reach out to the customer about payment options, cancel the subscription, or allow dunning to expire it.
- **Enrollment revocation** — Customers can cancel their entire subscription by revoking the enrollment in their banking app. This immediately cancels the active subscription in Recurly.

**Merchant-initiated actions:** When you expire a subscription manually or through dunning, Recurly sends a revocation request to the gateway to expire the mandate in the customer's banking app.

## Required fields

Always send the following customer data with Pix Automático transactions:

- Customer name and billing address
- Customer email address
- Customer phone number
- Tax ID and Tax ID type (required for Brazil)

## Retries and dunning

Pix Automático requires all retries to occur within the current billing period. For example, on a weekly subscription, the initial renewal attempt and all retries must occur within 7 days. It's important to **set your dunning window to match the billing period** to avoid dunning extending beyond the window where retries can occur.

Pix Automático retries are asynchronous and remain in a Scheduled state until Recurly receives an update from the gateway.

- Up to 3 retries are available per billing period.
- If all 3 retries fail after the initial renewal attempt, your configured dunning settings for the invoice/subscription apply.

# FAQs

<Accordion title="Which gateways support Pix Automático?">
  Pix Automático is supported through <a href="https://docs.recurly.com/recurly-subscriptions/docs/ebanx-gateway#/" target="_blank">Ebanx</a>. See the Ebanx documentation for setup and troubleshooting details.
</Accordion>

<Accordion title="Does Pix Automático use Recurly.js?">
  Pix Automático requires rendering an on-page QR code during signup. You'll receive a Base64-encoded QR code in the initial payload response. See the <a href="https://docs.recurly.com/recurly-subscriptions/docs/pix-automatico-integration-guide#/" target="_blank">Pix Automático Integration Guide</a> for implementation details.
</Accordion>

<Accordion title="How do I integrate Pix Automático into my checkout?">
  Pix Automático is supported via the V3 API. See the <a href="https://docs.recurly.com/recurly-subscriptions/docs/pix-automatico-integration-guide#/" target="_blank">Pix Automático Integration Guide</a> to get started.
</Accordion>