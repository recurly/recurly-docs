---
title: December 15, 2026 - Recurly Subscription Management
author: Eric Ghazal
hidden: true
published_at: '2026-12-11T16:02:54.913Z'
---
**December 15th** brings ...

| Release Date | Feature        | Type    | Potential Impact | Description / Overview                                                                                                                                     |
| ------------ | -------------- | ------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Dec 15       | App Management | Bug fix | Medium           | An external subscription will now properly expire when we receive a `DID_FAIL_TO_RENEW` notification from Apple.                                           |
| Dec 15       | V3 API         | Bug fix | Medium           | The PUT `/v3/subscriptions/{subscription_id}/cancel` will return a 422 error response when an attempt to cancel an already-cancelled subscription is made. |
|              |                |         |                  |                                                                                                                                                            |
|              |                |         |                  |                                                                                                                                                            |