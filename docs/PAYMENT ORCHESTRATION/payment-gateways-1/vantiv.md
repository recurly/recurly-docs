---
title: WorldPay US eCommerce (formerly Vantiv)
excerpt: >-
  Connect WorldPay eCommerce (formerly Vantiv/Litle) to Recurly to process card
  payments and Apple Pay for US and Canadian merchants — with automatic account
  updater and fraud filtering support.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<div class="rp-callout rp-callout-warning">
  <div><strong><i class="fa-solid fa-triangle-exclamation" aria-hidden="true"></i> Wrong guide?</strong> If you have a Worldpay username and password instead of a Vantiv/Litle Merchant ID, see the <a href="https://docs.recurly.com/docs/worldpaydlocal-latam-support" target="_blank">WorldPay dLocal / LATAM directions</a> instead.</div>
</div>

<div class="rp-page">
  <div class="rp-overview">WorldPay eCommerce (formerly Vantiv / Litle) integrates with Recurly to process credit card and Apple Pay payments for US and Canadian merchants. Before configuring the gateway, you must request permission from WorldPay to allow Recurly to connect to your account. This guide covers setup, currency configuration, account updater, and fraud filtering.</div>
  <div class="rp-plan"><i class="fa-solid fa-key" aria-hidden="true"></i> Available on all Recurly plans</div>
  <div class="rp-toc">
    <a class="rp-toc-pill" href="#definition"><span class="rp-toc-num">1</span>Definition</a>
    <a class="rp-toc-pill" href="#key-details"><span class="rp-toc-num">2</span>Key details</a>
    <a class="rp-toc-pill" href="#enable-the-gateway"><span class="rp-toc-num">3</span>Enable the gateway</a>
  </div>
</div>

### Prerequisites

<ul class="rp-list">
  <li>A WorldPay eCommerce (formerly Vantiv) merchant account.</li>
  <li>WorldPay's approval for Recurly to connect to your account — you must request this from WorldPay before setup.</li>
  <li>If you plan to use WorldPay's Automatic Account Updater, confirm configuration settings with your WorldPay account manager before enabling it in Recurly. Note: This is only supported in the older version of Vantiv on Recurly.</li>
  <li>If you plan on using WorldPay Vantiv and you have an existing Vantiv gateway, you will need to request WorldPay allow your credentials to access V12+ versions of Vantiv before migrating to the newer version of Vantiv now WorldPay.</li>
</ul>

### Limitations

<ul class="rp-list">
  <li>You must contact WorldPay to authorize Recurly's access before the integration can be configured.</li>
  <li>Fraud filtering and automatic account updater features depend on your individual gateway settings and guidance from your WorldPay account manager.</li>
  <li>Check <a href="http://support.worldpay.com/support/kb/gg/billdesk/content/prohibitedmerchantcategories.htm" target="_blank">WorldPay's prohibited business types</a> to confirm your business qualifies.</li>
<li>We do not support India e-mandates on WorldPay/Vantiv. For information on support for RBI mandates, see our <a href="/recurly-subscriptions/docs/rbi-regulations-update">RBI documentation</a>.</li>
<li>The older version of Vantiv does not support 3DS. Use the newer version if you require 3DS support.</li>
<li>The newer version of Vantiv, named 'Vantiv Now WorldPay', does not support inline Account Updater. You will need to enable Account Updater directly in Payment Settings.</li>
</ul>

# Definition

<div class="rp-definition">WorldPay eCommerce, formerly known as Vantiv or the Litle platform, is a payment gateway for US and Canadian merchants. It supports credit card processing and Apple Pay across recurring subscriptions, one-time purchases, and MOTO transactions. Optional features include WorldPay's Automatic Account Updater and fraud filtering — both configured through your WorldPay account manager.</div>

# Key details

<table class="rp-gw-table">
  <tr class="rp-thead-row"><td>Feature</td><td>Details</td></tr>
  <tr><td>Services that work with Recurly</td><td>Payment processing, recurring subscriptions, <a href="https://docs.recurly.com/recurly-subscriptions/docs/moto-transactions#/" target="_blank">MOTO</a> processing</td></tr>
  <tr><td>Supported operations</td><td>Verify, Purchase, Authorize and Capture (separate), Void, Refund</td></tr>
  <tr><td>Supported payment types</td><td>Credit card, Apple Pay</td></tr>
  <tr><td>Supported card brands</td><td>Visa, Mastercard, Amex, Discover, Union Pay, JCB, Diners Club</td></tr>
  <tr><td>Gateway-specific 3DS2 supported</td><td>No</td></tr>
  <tr><td>Unified 3DS2 supported</td><td>Yes, on the newer version</td></tr>
  <tr><td>Card on file supported</td><td>Yes</td></tr>
  <tr><td>Regions</td><td>US and Canada</td></tr>
  <tr><td>Currencies</td><td><a href="https://docs.recurly.com/docs/currency-support-by-gateway" target="_blank">See all available</a></td></tr>
</table>

<div class="rp-callout rp-callout-tip">
  <div><strong><i class="fa-solid fa-lightbulb" aria-hidden="true"></i> Tip</strong> Before going live, see Recurly's <a href="https://docs.recurly.com/docs/how-to-test-your-gateway" target="_blank">guide to testing gateway configurations</a> to verify your payment setup is working correctly.</div>
</div>

## Automatic Account Updater

Recurly supports Account Updater across all gateways. Optionally, you can also enable WorldPay's specialized Automatic Account Updater in your Recurly gateway settings. When enabled, Recurly makes an additional transaction attempt after a hard decline to obtain any card updates available through WorldPay.

**NOTE:&#x20;**&#x54;his feature is only supported on the older instance of Vantiv in Recurly's implementation.

<Image src="https://files.readme.io/faa14a7-image.png" align="center" width="75%" border={true} />


## Fraud filtering

WorldPay offers fraud filtering products to help identify and prevent fraudulent transactions. Recurly recommends enabling fraud filtering for WorldPay accounts. To learn about available options and activate the features that fit your business, contact your WorldPay account manager.

# Enable the gateway

## Step 1: Set up your merchant account

If you don't already have a WorldPay eCommerce merchant account, establish one before proceeding.

## Step 2: Request connection permission

Contact WorldPay and request permission for Recurly to access and connect to your WorldPay eCommerce account. You cannot proceed with Recurly configuration until this access is granted.

## Step 3: Add WorldPay in Recurly

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Open Payment Gateways</h4><p>In Recurly, navigate to <strong>Configuration → Payment Gateways</strong> and select <strong>Vantiv</strong> from the available options.</p></div>
  </div>
</div>

## Step 4: Configure gateway settings

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Select accepted card types</h4><p>Under <strong>Accepted Credit Card Types</strong>, select the card brands you want to accept.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">2</div>
    <div><h4>Add currencies</h4><p>In the <strong>Accepted Currencies</strong> section, use the dropdown under <strong>Available Currencies</strong> to add all currencies associated with your WorldPay/Vantiv account(s).</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">3</div>
    <div><h4>Enter Merchant IDs</h4><p>In the same Accepted Currencies section, enter your WorldPay/Vantiv Merchant ID for each selected currency under <strong>Merchant IDs for Selected Currencies</strong>.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">4</div>
    <div><h4>Configure Zero Dollar Authorizations (optional)</h4><p>If your WorldPay account supports Zero Dollar Authorizations, select the eligible card types under <strong>Zero Dollar Authorizations (Advanced)</strong>.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">5</div>
    <div><h4>Enable Automatic Account Updater (optional)</h4><p>Check the Automatic Account Updater option to allow Recurly to make an additional attempt after a hard decline to obtain card updates from WorldPay.</p></div>
  </div>
  <div class="rp-step">
    <div class="rp-step-num">6</div>
    <div><h4>Save the gateway</h4><p>Click <strong>Add Payment Gateway</strong> when your configuration is complete.</p></div>
  </div>
</div>

## Step 5: Test the integration

Run test transactions to confirm the integration is working. Review results and address any errors before going live.

## Step 6: Configure fraud filtering

Contact your WorldPay account manager to discuss fraud filtering options and activate the features best suited for your business.

<div class="rp-callout rp-callout-tip">
  <div><strong><i class="fa-solid fa-lightbulb" aria-hidden="true"></i> Tip</strong> After going live, monitor your gateway's performance regularly and keep your WorldPay account settings in sync with your Recurly configuration to avoid disruptions.</div>
</div>