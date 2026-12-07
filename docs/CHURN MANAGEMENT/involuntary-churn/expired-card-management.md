---
title: Expired card management
excerpt: >-
  Recurly's Expired Card Management automatically extends expiring card dates
  before renewal to reduce transaction failures and involuntary churn — no setup
  required.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<div class="rp-page">
  <div class="rp-overview">Expired Card Management proactively handles expiring credit cards to prevent renewal failures. When a card is approaching its expiration date, Recurly temporarily extends the date on file — giving subscribers time to update their details without losing access to their service.</div>
  <div class="rp-plan"><i class="fa-solid fa-key" aria-hidden="true"></i> Available on all Recurly plans</div>
  <div class="rp-toc">
    <a class="rp-toc-pill" href="#definition"><span class="rp-toc-num">1</span>Definition</a>
    <a class="rp-toc-pill" href="#key-benefits"><span class="rp-toc-num">2</span>Key benefits</a>
    <a class="rp-toc-pill" href="#key-details"><span class="rp-toc-num">3</span>Key details</a>
    <a class="rp-toc-pill" href="#faqs"><span class="rp-toc-num">4</span>FAQs</a>
  </div>
</div>

### Limitations

<ul class="rp-list">
  <li>The success rate of automatic card date extensions may vary by card issuer and network.</li>
  <li>Not all credit cards support automatic updates.</li>
</ul>

# Definition

<div class="rp-definition">Expired Card Management is a Recurly feature that temporarily extends the expiration date on credit cards approaching expiry before an upcoming billing cycle. Rather than waiting for a transaction to decline, Recurly keeps the payment path open through the renewal window, reducing hard declines and giving subscribers time to update their details without any service interruption. This is intentionally distinct from <a href="https://docs.recurly.com/docs/account-updater" target="_blank">Account Updater</a> — instead of replacing card data automatically, Recurly selects a future expiration date to avoid conflicts with card network updates.</div>

# Key benefits

<div class="rp-benefits">
  <div class="rp-benefit">
    <div class="rp-benefit-icon"><i class="fa-solid fa-circle-check" aria-hidden="true"></i></div>
    <strong>Uninterrupted subscriber experience</strong>
    <span>Subscribers keep access to their services without needing to manually update card details before renewal.</span>
  </div>
  <div class="rp-benefit">
    <div class="rp-benefit-icon"><i class="fa-solid fa-user-check" aria-hidden="true"></i></div>
    <strong>Reduced involuntary churn</strong>
    <span>Fewer subscription lapses caused by expired cards means more revenue retained without subscriber intervention.</span>
  </div>
  <div class="rp-benefit">
    <div class="rp-benefit-icon"><i class="fa-solid fa-shield-halved" aria-hidden="true"></i></div>
    <strong>Revenue protection</strong>
    <span>Prevent transaction failures from expiring cards from becoming lost revenue.</span>
  </div>
  <div class="rp-benefit">
    <div class="rp-benefit-icon"><i class="fa-solid fa-chart-line" aria-hidden="true"></i></div>
    <strong>Recovery insights</strong>
    <span>Track the feature's impact through the Recovered Revenue dashboard in Analytics.</span>
  </div>
</div>

# Key details

## How it works

When a credit card is set to expire before an upcoming billing cycle, Recurly temporarily extends the expiration date on file. This reduces the likelihood of hard declines at renewal and gives subscribers a window to update their card before any service interruption.

<Callout icon="far fa-circle-info" theme="info">
  ### Discover limitation

  Due to Discover Brand regulations, this feature will only take action on Visa, Mastercard, and American Express brand cards. Recurly recommends using Account Updater to ensure Discover brand cards receive timely expiration date updates for recurring subscriptions.
</Callout>

## Setup

No setup required. Expired Card Management applies automatically to all accounts once your site is in production.

## Monitor recovered revenue

<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">1</div>
    <div><h4>Open Churn Management analytics</h4><p>In the Recurly Admin Console, navigate to <strong>Analytics → Churn Management</strong>.</p></div>
  </div>
</div>


<Image src="https://files.readme.io/923e69675ea298398d1a5765cfa10f7a6ee9978880fea7320649833e1952a036-image.png" align="center" width="30%" border={true} />


<div class="rp-steps">
  <div class="rp-step">
    <div class="rp-step-num">2</div>
    <div><h4>Open the Recovered Revenue dashboard</h4><p>View the impact of expired card management over time, including recovery rates and patterns in card expiration behavior.</p></div>
  </div>
</div>


<Image src="https://files.readme.io/b42da2c011c01b0cb7cead9274f8c0cad6a47f7bd0b066123402fc0252967248-image.png" align="center" width="75%" border={true} />


# FAQs

<Accordion title="How does Recurly handle expired credit cards?">
  Rather than replacing card data automatically, Recurly temporarily extends the expiration date on expiring cards. This reduces the chance of payment failures and hard declines at renewal, while avoiding any overlap or conflict with Account Updater services.
</Accordion>

<Accordion title="How does this feature reduce involuntary churn?">
  Involuntary churn often occurs when outdated payment details cause transactions to fail. By keeping expiring cards active through the renewal window, Recurly reduces failed transactions — and the subscriber losses that follow.
</Accordion>

<Accordion title="Can I measure the revenue recovered through Expired Card Management?">
  Yes. The Recovered Revenue dashboard in Analytics shows recovery rates and the revenue preserved through both expired card management and retry logic, giving you a clear view of the feature's impact.
</Accordion>