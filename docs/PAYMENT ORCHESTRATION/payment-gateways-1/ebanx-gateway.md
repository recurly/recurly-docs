---
title: Ebanx (APAC and LATAM)
excerpt: >-
  Connect Ebanx to Recurly to process Credit Cards in LATAM, UPI AutoPay, Pix
  Automatico, and Mercado Pago subscription payments across India, Brazil, and
  Latin America. The gateway also supports UPI, Pix, and Mercado Pago in LATAM
  for one time customer-initiated purchases.
deprecated: false
hidden: false
metadata:
  title: Recurly | Ebanx Gateway Integration - APAC and LATAM processing
  description: ''
  keywords:
    - ebanx
    - recurly
    - latam subscriptions
    - upi autopay subscriptions
    - argentina
    - colombia
    - mexico
    - card processing subscriptions in latin america
  robots: index
next:
  description: ''
---
<div class="rp-page">
  <div class="rp-overview">Ebanx is a payment management platform focused on emerging markets in India and Latin America. Integrating it with Recurly lets you process recurring subscription payments via UPI AutoPay (India), Pix Automatico (Brazil), and Mercado Pago (Brazil, Mexico, Chile, Uruguay, and Argentina), as well as certain Latin American APMs for One Time Use and Credit Cards in supported Latin American countries. An existing Ebanx relationship is required to enable this integration.</div>
  <div class="rp-plan"><i class="fa-solid fa-key" aria-hidden="true"></i> Available on all Recurly plans</div>
  <div class="rp-toc">
    <a class="rp-toc-pill" href="#definition"><span class="rp-toc-num">1</span>Definition</a>
    <a class="rp-toc-pill" href="#key-details"><span class="rp-toc-num">2</span>Key details</a>
    <a class="rp-toc-pill" href="#configuring-ebanx-in-recurly"><span class="rp-toc-num">3</span>Configuring Ebanx in Recurly</a>
    <a class="rp-toc-pill" href="#configuring-webhooks-in-ebanx"><span class="rp-toc-num">4</span>Configuring webhooks in Ebanx</a>
    <a class="rp-toc-pill" href="#subscription-behavior"><span class="rp-toc-num">5</span>Subscription behavior</a>
    <a class="rp-toc-pill" href="#faqs"><span class="rp-toc-num">6</span>FAQs</a>
  </div>
</div>

### Limitations

<ul class="rp-list">
  <li><strong>Credit cards outside of LATAM is not supported</strong> — card payments for customers outside of supported countries is not supported and will result in declines / errors. If you require processing support for cards outside of supported countries, please reach out to your Recurly contacts.</li>
 <li><strong>If you are processing cards in Argentina</strong> -- You must have your own account with Avalara or Vertex to handle Argintinian tax management.</li>
  <li><strong>UPI mandate migration not supported</strong> — Customer mandates on another platform cannot be migrated to Recurly. Customers must cancel existing mandates and resubscribe. Enrollments are tightly coupled with the acquiring partner, merchant, and consumer — when the acquiring partner changes during a migration, re-enrollment is required per RBI and NPCI rules.</li>
<li>We do not support India e-mandates or tokens on Ebanx when using Cards. For information on support for RBI mandates, see our <a href="/recurly-subscriptions/docs/rbi-regulations-update">RBI documentation</a>.</li>
  <li><strong>UPI transaction limit</strong> — RBI mandates limit individual transactions to 15,000 INR without a consumer two-factor flow. This 2FA is handled by the customer's bank UPI app and is not customizable. Plans, or the combined amount of plans sent in the same purchase signup request, should be at or below 15,000 INR to avoid renewal rejections. See <a href="/docs/upi-autopay#/" target="_blank">UPI AutoPay</a> documentation for details.</li>
  <li><strong>UPI billing info updates not supported</strong> — If a customer needs to update their payment method to something new, they must cancel their existing mandate/subscription and re-subscribe or handle payment method updates within their banking app.</li>
  <li><strong>Ad-hoc / One Time purchases do not store billing info</strong> — Customer-initiated one-time purchases are available through UPI, Pix, and Mercdo Pago, but these APMs are ephemeral in nature, meaning there is no information stored in Recurly. As such, they are not available for one-click purchases for customers or MIT use cases, such as force collection. Customers must enter the purchase flow for every line item purchase.</li>
  <li><strong>Recurly.js not supported for certain APMs</strong> — UPI for one time purchases, UPI AutoPay, Pix for One time purchases, and Pix Automatico require direct API integration. Recurly.js is not supported for these payment methods.</li>
  <li><strong>Refunds must be full amount in certain cases</strong> — Partial refunds are not supported through Ebanx on all APMs.</li>
  <li><strong>Chargebacks not reflected</strong> — Chargebacks are not currently supported or reflected in Recurly.</li>
  <li>See individual payment method pages for additional limitations.</li>
</ul>

# Definition

<div class="rp-definition">Ebanx is a full-service payment management platform built for emerging markets in India and Latin America. It supports subscription mandate enrollment, recurring transactions, and refunds for UPI AutoPay, Pix Automatico, and Mercado Pago. You'll need an existing Ebanx relationship and a valid Integration Key to connect Ebanx with Recurly.</div>

<div class="rp-definition">Beyond subscription behavior, Recurly also supports the one-time purchase versions of LATAM and Indian APMs including UPI, Pix, and Mercado Pago. These APMs are ephemeral in nature and do not store billing info for future usage.</div>

# Key details

<table class="rp-gw-table">
  <tr class="rp-thead-row"><td>Feature</td><td>Details</td></tr>
  <tr><td>Services that work with Recurly</td><td>Payment processing, subscriptions, <a href="/docs/expire-subscription#/auto-cancellation-of-a-subscription" target="_blank">automatic subscription cancellation</a></td></tr>
  <tr><td>Supported operations</td><td>Subscription mandate enrollment, recurring transactions, One time purchases (UPI, Pix, Mercado Pago, and Cards) , Authorize and Capture (cards only), voids (on cards), refunds</td></tr>
  <tr><td>Supported payment types</td><td><a href="/docs/credit-cards">Credit Cards</a>, <a href="/docs/upi-autopay#/" target="_blank">UPI and UPI AutoPay</a>, <a href="/docs/pix-automatico#/" target="_blank">Pix and Pix Automatico</a>, <a href="/docs/mercadopago#/" target="_blank">Mercado Pago and Mercado Pago Connect</a></td></tr>
  <tr><td>Supported card brands</td><td>Visa, MasterCard, Discover, American Express, and Ebanx-supported regional brands.</td></tr>
  <tr><td>Gateway-specific 3DS2 supported</td><td>Yes</td></tr>
  <tr><td>Card on file supported</td><td>Yes</td></tr>
  <tr><td>Regions</td><td>UPI and UPI AutoPay: India. Pix, Pix Automatico, Mercado Pago, and Mercado Pago Connect: Brazil. Mercado Pago: Mexico, Chile, Uruguay, and Argentina. Credit Cards: Argentina, Brazil (credit only), Chile, Colombia, Costa Rica, Dominican Republic, Ecuador, Dominican Republic, Guatemala, Mexico, Panama, Paraguay, Peru, and Uruguay.</td></tr>
  <tr><td>Currencies</td><td>INR (UPI only), BRL (Cards, Pix /Pix Automatico, and Mercado Pago/ MP Connect), ARS, CLP, MXN, UYU (Cards and Mercado Pago only), EUR (cards only), PEN (cards only), and COP (cards only).</td></tr>
  <tr><td>Additional feature support</td><td>Cross-border and local settlement, Card network routing (for regional card brands), and specialized tax handling.</td></tr>
</table>

## Integration guides

Refer to the individual payment method guides for implementation details:

- <a href="/docs/latam-credit-card-integration-guide" target="_blank">LATAM Card integration guide</a>
- <a href="/docs/upi-autopay-integration-guide#/" target="_blank">UPI and UPI AutoPay integration guide</a>
- <a href="/docs/pix-automatico-integration-guide#" target="_blank">Pix and Pix Automatico integration guide</a>
- <a href="/docs/mercado-pago-integration-guide" target="_blank">Mercado Pago and MP Connect integration guide</a>

**Please Note:&#x20;**&#x49;t is highly recommended to subscribe to [Ebanx's status page](https://status.ebanx.com/) for updates on scheduled maintenance alerts to avoid unexpected downtime for payment processing.

## Required fields

Ebanx requires specific fields for proper subscription and transaction handling.

### Credit Cards

* Credit Card number, Expiry date, CVV (when customer is in session)
* Customer Information: email address, first and last name, billing address, customer phone number
* Tax ID and Tax ID type (conditional)
* Customer date of birth (conditional) -- this is a new field in the Recurly V3 API that will need to be sent.

***

### UPI / UPI AutoPay

- VPA (UPI AutoPay) via PGR array. For QR / App Intent flows, send Payment Type and Authentication Type and omit the VPA.
- Customer email address
- Customer first and last name
- Customer billing address (street address, city, region/state, country, postal/PIN code)
  - **Street address** — House/street name and number (e.g., HOUSE NO. 32, MG ROAD)
  - **City** — Locality and city (e.g., VILLAGE OF AMARPUR, NEW DELHI)
  - **State** — State or union territory (e.g., MAHARASHTRA)
  - **Postal code** — PIN code (e.g., 110019)
  - **Country** — Country code (e.g., IN)
- Customer phone number

***

### Pix, Pix Automatico, Mercado Pago, and Mercado Pago (MP) Connect

- Customer name
- Customer billing address
- Customer email address
- Customer phone number
- Tax ID and Tax ID type (required for Brazil)

<div class="rp-callout rp-callout-warning">
  <div><strong><i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i> Warning</strong> Failing to send required fields — especially Tax IDs for Brazil — will cause signup and/or renewal failures.</div>
</div>

## Taxation Guidelines

Ebanx requires tax handling for certain countries including Colombia and Argentina. If you are processing credit cards in these regions, please follow the instructions below.

### Argentina&#x20;

Recurly's tax service doesn't support Argentinian VAT by default. You must have an Avalara account that supports returning the 21% Tax amount so that taxes are displayed and handled properly for this region. Taxes shown are estimates as Ebanx handles tax collection separately behind-the-scenes through their own processes.

### Colombia&#x20;

You should enable Colombian sales tax in either Recurly Tax handling, Vertex, or Avalara, and ensure that, if you are using a Local Settled account, you have the "Single Transaction and Parameter Taxes" enabled in Recurly. See Step 6 below.

## APM Mandate preferences

Ebanx APMs (UPI, Mercado Pago, and Pix Automatico) use subscription-level mandate IDs assigned to a customer's subscription at signup. Customers can revoke or pause (UPI only) their mandate from their banking app, which affects the subscription in Recurly. This does not apply to credit card usage.

- Customers cancelling or pausing mandates in their banking app are handled automatically.
- Pausing and resuming subscriptions via a banking app is currently supported with UPI only.

## One Time Customer Initiated Payments

Pix, Mercado Pago, and UPI in their one-time form are all ephemeral in nature and do not store billing info or tokens inside Recurly. The customer must enter checkout and authenticate through the chosen APMs method (QR code, App Link, etc.) for every line item purchase. The Mandate on file, if they have a subscription, cannot be substituted for one-click checkout use cases. Finally, the payment methods cannot be used together on the same transaction.&#x20;

If a customer does not already have billing information of another type on file, such as a customer who only makes line item purchases, you will see their Account has no stored billing info, but maintains a transaction log. This is expected.

See each individual payment method's Integration guide for more details.

# Configuring Ebanx in Recurly

## Step 1: Obtain Ebanx credentials

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Log in to your Ebanx account</h4><p>Engage with Ebanx to address any applicable contracts and fees before proceeding. Switch your Ebanx Dashboard to <strong>Production mode</strong> for production keys, or <strong>Sandbox mode</strong> for sandbox keys.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">2</div>
    <div><h4>Open Account Settings</h4><p>Click your name in the top-right corner and select <strong>Account Settings</strong>, then choose the <strong>Integration</strong> tab.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">3</div>
    <div><h4>Copy your Integration Key</h4><p>Copy the <strong>Integration Key</strong> — only this key works with Recurly. The Public Integration Key will not function.</p></div>
  </div>
</div>

## Step 2: Enter credentials in Recurly

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Open Payment Gateways</h4><p>In Recurly, navigate to <strong>Configuration → Payment Gateways</strong>, click <strong>Add a New Gateway</strong>, and select <strong>Ebanx</strong>.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">2</div>
    <div><h4>Enter your Integration Key</h4><p>Paste your Integration Key into the <strong>Integration Key</strong> field.</p></div>
  </div>
</div>


<Image src="https://files.readme.io/36f169d074f9f16c9524fb217cb56bac7150d1a642e731905cbf254b1bcdcc62-Ebanx-Credentials.png" align="center" width="75%" border={true} />


## Step 3: Set your payment methods

Under **Alternative Payment Methods**, enable **UPI AutoPay**, **Pix Automatico**, and/or **Mercado Pago** as applicable. For Card payments, choose your applicable brands you wish to support. If you're using One time variants UPI, Pix, and Mercado Pago, there is no need to enable additional behaviors. They are bundled with their recurring counterparts.

![](https://files.readme.io/c93f891f762c9ee33bba73c2d1b59cb0c42ef6fb56927a617028cf69bf2c8f42-Screenshot_2026-09-29_at_4.43.50_PM.png)

<br />

## Step 4: Enable currencies

Enable the correct currencies for each payment method:

- **UPI and UPI AutoPay** — INR only
- **Pix and Pix Automatico** — BRL only
- **Mercado Pago** **and Mercado Pago Connect** — BRL, ARS, CLP, MXN, or UYU
- **Cards&#x20;**— USD, BRL, ARS, EUR, COP, CLP, MXN, or UYU

<Image src="https://files.readme.io/600a44b64c656f8fb619fb5a108bebe409720b3abd690b8b63a28a12d81e103c-Screenshot_2026-09-29_at_4.44.51_PM.png" align="center" width="75%" border={true} />


## Step 5: Select your settlement model

Choose your operational settlement model. Confirm this setting with Ebanx before going live — an incorrect selection will disrupt processing and cause settlement delays.

- **Cross-border** _(default, recommended for most merchants)_ — Ebanx handles the regulatory last mile on your behalf. You're funded in USD.
- **Local settlement** _(advanced, uncommon)_ — You handle the regulatory last mile yourself. You're funded in local currency.


<Image src="https://files.readme.io/67abf31963d7378f34d4ae4b5ab00de6ab5d426a44c3039f7dbfef460379245f-Ebanx_Settlement_Configuration.png" align="center" width="75%" border={true} />


Selecting **Local Settlement** will display a warning. If you've confirmed with Ebanx that your account uses local settlement, proceed. Otherwise, revert to **Cross-Border**.


<Image src="https://files.readme.io/15ffd815a4c79a8ff62316c89cee02a6a976f6329b5b3a4543dc16e57136f6a8-Screenshot_2026-07-06_at_9.22.46_AM.png" align="center" width="75%" border={true} />

## Step 6: Enable Single Transaction and Parameter Taxes

If you are processing in Colombia, and have a Local Settlement Ebanx account, ask your Ebanx representative if this feature is enabled for your account and ensure the box is Checked appropriate whether it is enabled or not at Ebanx.

- **Enabled**: When processing in Colombia via Local Settlement accounts, we will declare Colombian taxes per transaction for regulatory purposes.
- **Disabled**: When processing in Colombia via Local Settlement accounts, we will NOT declare Colombian taxes per transaction.&#x20;

<Callout icon="far fa-circle-info" theme="info">
  ### Tax Regulation Note

  Since this is a tax regulatory setting, be sure you have it properly enabled or disabled before processing production transactions.
</Callout>

Since this is a tax regulatory setting, be sure you have it properly enabled or disabled before processing production transactions.

## Step 7: Save and enable the gateway

Click **Add Payment Gateway**. Ebanx will appear in your Production Gateways list in Recurly with a status of **Enabled**.

## Step 8: Test the configuration

Run a test transaction in development mode on your Recurly sandbox site before going live. If your settlement model is set incorrectly, you'll receive an Authentication error.

## Step 9: Adjust dunning settings

<div class="rp-callout rp-callout-important">
  <div><strong><i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i> Important</strong> Ensure your dunning settings do <strong>not</strong> immediately expire invoices. If invoices are set to expire a subscription immediately, retries will not occur. See <a href="https://docs.recurly.com/recurly-subscriptions/docs/static-retries" target="_blank">Static Retries documentation</a> for details on retry behavior for Ebanx payment methods.</div>
</div>

## Step 10: Go live

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Confirm production credentials</h4><p>Verify your Recurly site has production Ebanx credentials entered and your Ebanx account is in Production mode.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">2</div>
    <div><h4>Enable production webhooks</h4><p>Ensure Ebanx production webhooks are enabled before launch. See <a href="#configuring-webhooks-in-ebanx">Configuring webhooks in Ebanx</a> below.</p></div>
  </div>
</div>

<div class="rp-callout rp-callout-tip">
  <div><strong><i class="fa-solid fa-lightbulb" aria-hidden="true"></i> Tip</strong> Keep your Ebanx credentials secure and limit access to authorized personnel. Consult your Ebanx representative to confirm your account is in good standing and compliant with all relevant regulations.</div>
</div>

# Configuring webhooks in Ebanx

<div class="rp-callout rp-callout-important">
  <div><strong><i class="fa-solid fa-circle-exclamation" aria-hidden="true"></i> Important</strong> Enrollment, mandate status, and payment updates will not function correctly without webhook setup. Complete these steps in <strong>both</strong> your production and sandbox Ebanx environments.</div>
</div>

## Set the Recurly callback endpoint

The state of your Ebanx dashboard (sandbox or production) determines which service URLs are updated. Sandbox Ebanx URLs must point to Recurly sandbox sites; production URLs must point to production Recurly sites.

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Open Integration Settings</h4><p>Log in to your Ebanx Dashboard, click your user in the top right, and select <strong>Account Settings → Integration</strong>.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">2</div>
    <div><h4>Enter your callback URL</h4><p>In the <strong>Status change notification URL</strong> field, enter your Recurly callback URL using the format below. Replace <code>YOUR_SUBDOMAIN</code> with your Recurly subdomain (visible in your Recurly URL as <code>YOUR_SUBDOMAIN.recurly.com</code>).</p></div>
  </div>
</div>

`https://callbacks.recurly.com/ebanx/YOUR_SUBDOMAIN`

For EU-hosted Recurly sites, use:

`https://callbacks.eu.recurly.com/YOUR_SUBDOMAIN`

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">3</div>
    <div><h4>Save your settings</h4><p>Click <strong>Save integration settings</strong> at the bottom of the page.</p></div>
  </div>
</div>

# Subscription behavior

## Retries and dunning

Retries are supported for UPI AutoPay, Pix Automatico, and Mercado Pago Connect when your dunning settings are **not** configured to expire subscriptions immediately. See the <a href="https://docs.recurly.com/recurly-subscriptions/docs/static-retries#/" target="_blank">Static Retries documentation</a> and each individual payment method's page for method-specific retry behavior.

Card-based payment methods follow our normal retry behavior including Standard or Intelligent retries for merchants who use this enhanced feature.

## Transaction, invoice, and subscription status

For <a href="https://docs.recurly.com/docs/upi-autopay#/" target="_blank">UPI AutoPay</a> and <a href="https://docs.recurly.com/recurly-subscriptions/docs/pix-automatico#/" target="_blank">Pix Automatico</a>, subscriptions become active immediately, but transactions and invoices remain in a scheduled/processing state until the pre-renewal notification is received and payment is triggered. If a customer doesn't authorize enrollment or payment via their banking app, the transaction will fail and the subscription will be expired upon rejection.

## Supported subscription types

- Trial subscriptions with payment data on file
- Non-trial subscriptions
- Ramp (the mandate, where applicable, will use your highest ramp amount)
- Standard (weekly, monthly, etc) with fixed amounts
- **Note:&#x20;**&#x4B;eep in mind that Pix Automatico leverages strict guidelines on subscription timing. You must offer one or more of the following cadences: Weekly, Monthly, Quarterly, Bi-Annually (every 6 months), or Yearly. Any other cadence will be rejected.

## Features not supported with Ebanx

The following are not supported across Ebanx APMs payment methods. These limitations do not include credit card processing.

- Certain payment methods do not support separate Verification, Auth and Capture. This behavior is limited to card-based payments only.
- Subscription upgrades via APMs — mandate amounts and frequency are controlled by the customer's banking app; changes in Recurly can cause declines.
- Excluding credit cards, trials without payment data on file is not supported.
- Non-Net-0 terms — Ebanx APMs must be charged on the specific day noted in the mandate; terms above Net-0 can cause failures.
- Account hierarchy — mandates associated with a parent or child account won't apply to recurring subscriptions
- Aggregated or calendar invoicing — combining existing subscriptions is against mandate regulations in India and LATAM banking institutions
- Bundling subscriptions — same restriction as calendar aggregation
- Merchant admin-created subscriptions — MIT subscription enrollments are not permitted per NPCI regulations (India) and LATAM banking institutions, due to pre-debit notification and consumer authentication requirements

**UPI / APAC specific:**

- Billing info updates must be made by customers directly in the UPI app

# FAQs

<Accordion title="My UPI subscription is failing. How can I fix this?">
  Confirm the subscription price hasn't changed without re-engaging the customer. Also make sure the customer is responding to UPI app push notifications — this is especially important for charges above 15,000 INR, which require a two-factor authorization step in the customer's banking app.
</Accordion>

<Accordion title="I updated my customer's VPA, but the original account was charged. How do I fix this?">
  Billing info updates through Recurly APIs are not supported with UPI AutoPay. If a customer has a new VPA, they must re-enroll: cancel the current subscription and have the customer re-subscribe using their new VPA. If they only need to update their bank account details, they can do so directly in the UPI app.
</Accordion>

<Accordion title="A subscription renewal failed and I cannot attempt collection. Why?">
  Merchant-initiated one-time transactions — including one-time invoices and force collections — are not supported with UPI AutoPay. Contact your customer directly about alternative payment options.
</Accordion>

<Accordion title="I converted a Pix trial early and it declined. Why?">
  Pix Automatico transactions have a waiting period between consumer authentication and the date the first renewal charge can be triggered. This date is set in the original signup request and cannot be modified. Avoid forced or early trial conversions for Pix subscriptions.
</Accordion>

<Accordion title="I'm getting an Authentication Failure, but my API key is correct. Why?">
  Check two things. First, verify your settlement model is correct — cross-border and local settlement accounts are on different gateway-level environments, so a valid API key sent to the wrong environment will return an Authentication error. Second, confirm whether your key is a sandbox or production key. Production keys in Recurly's sandbox or development mode sites will also trigger this error. Use sandbox keys for development mode, and production keys for sandbox or production sites.
</Accordion>

<Accordion title="My customer made a line item purchase, but I don't see their billing info stored. Why?">
  If they used an alternative payment method, such as UPI, Mercado Pago, or Pix to make their one-time purchase, these APMs do not offer a storage model such as a token or reference to charge in the future. These are ephemeral APMs, and the customer must re-enter checkout and authenticate for every purchase.&#x20;
</Accordion>
