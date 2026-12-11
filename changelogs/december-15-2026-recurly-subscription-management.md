---
title: December 15, 2026 - Recurly Subscription Management
author: Eric Ghazal
hidden: true
published_at: '2026-12-11T16:02:54.913Z'
---
**December 15th** brings ...

| Release Date | Feature                | Type        | Potential Impact | Description / Overview                                                                                                                                                                                                                     |
| ------------ | ---------------------- | ----------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Dec 15       | Stripe Gateway         | Enhancement | Medium           | Specifically for Stripe, when using Klarna, Recurly will send all Subscriptions sent in a single subscription request to ensure the proper Klarna category is used for the customer.                                                       |
| Dec 15       | App Management         | Bug fix     | Medium           | An external subscription will now properly expire when we receive a `DID_FAIL_TO_RENEW` notification from Apple.                                                                                                                           |
| Dec 15       | V3 API                 | Bug fix     | Medium           | The PUT `/v3/subscriptions/{subscription_id}/cancel` will return a 422 error response when an attempt to cancel an already-cancelled subscription is made.                                                                                 |
| Dec 15       | Expiry Date Forwarding | Enhancement | Medium           | Discover cards will be omitted from expiry date forwarding due to Discover regulations. It is recommended that Merchants enroll in Account Updater to keep their customer's cards up to date and ensure accuracy in expiration date usage. |
|              | Card Connect Gateway   | Enhancement | Low              | We'll be making some minor improvements to the gateway to ensure advice codes are properly handled in our platform.                                                                                                                        |