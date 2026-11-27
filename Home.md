
The `owned` view can be the main camera card on an active page. `billing-retry` **without** an active Apple grace period must not imply continued access. `reactivated` is a temporary success message over the current paid state, not a durable billing state.

## Data and responsibility map

| Moment | iPhone sends / does | Backend returns / does | Apple does |
| --- | --- | --- | --- |
| Open Plans | GET account status and mobile policy; ask StoreKit for approved IDs | Allowed products, copy, trial/entitlement dates, camera records, purchase flag | Localized title, price, currency, period, introductory offer eligibility |
| Save Plan | POST selected product ID | Saves preference and optional reminder; **does not schedule a charge** | Nothing |
| Start purchase | POST selected product ID | Checks user/product/flag; returns stable UUID `appAccountToken` and attempt ID | Nothing yet |
| Confirm purchase | Calls `requestPurchase` with Apple product ID and token | Nothing yet | Shows native sheet; returns success, pending, cancel, or error |
| Success | POST signed transaction JWS and attempt ID | Verifies Apple signature, bundle ID, environment, product, account token, expiration/revocation; records transaction idempotently; returns fresh status | Signs transaction |
| After verification | Finishes StoreKit transaction; reloads status | Serves authoritative entitlement | May renew later without the app open |
| Renewals and changes | Refreshes status on app open and foreground | Receives and verifies App Store Server Notifications V2; reconciles with App Store Server API | Sends renewal, retry, expiry, refund, renewal-off events |
| Restore | Reads available StoreKit transactions; submits them for verification | Re-links only when account policy permits; otherwise returns mismatch | Supplies existing transactions |
| Manage subscription | Opens native Apple management screen | Reflects later Apple updates | Handles cancellation, plan change, payment method |
| Camera return / keep | Requests label or physical checkout | Tracks shipment, deadlines, camera payment, ownership | IAP is not used for physical camera charge |

Suggested status response fields: `entitlement.type`, `entitlement.active`, `trial.started_at`, `trial.ends_at`, `subscription.product_id`, `subscription.current_period_ends_at`, `subscription.auto_renew_enabled`, `subscription.billing_retry`, `subscription.grace_period_ends_at`, `subscription.original_transaction_id`, `clips.delete_at`, and `cameras[]` with `paid_months`, `owned_at`, `return_required`, `return_due_at`, `return_status`. Return server timestamps in UTC; the phone formats local dates. Include a `revision` or `updated_at` so stale responses cannot overwrite newer state.

Backend product objects can provide `id`, description, period, recommendation, and optional marketing text. The checkout price must match the **current StoreKit localized price** and offer. If StoreKit cannot load a real price, display `—` and prevent an ambiguous purchase.

## Edge cases and expected behavior

| Edge case | Expected handling |
| --- | --- |
| User dismisses Apple sheet | No access or server status change; return to previous page. |
| Ask to Buy / deferred approval | Show `pending`; no paid entitlement. Process success when Apple later approves, even after app restart. |
| Apple charged, but app loses network before verification | Preserve/replay the transaction; backend notification may grant access first; retry verification and refresh status. Never state “you weren't charged” until reconciled. |
| Backend verifies, but app closes before `finishTransaction` | On next launch, repeat verification safely, then finish. Backend deduplicates by transaction ID. |
| Double tap or repeated callbacks | Disable duplicate checkout while an attempt runs; idempotent backend writes keyed by Apple transaction ID and notification UUID. |
| App receives an old notification after a new one | Verify both, then recompute from Apple transaction/status data; do not let old data replace a newer entitlement. |
| Apple ID purchase belongs to a different Overvak account | Show `mismatch`; do not grant access or transfer the purchase automatically. Provide account recovery/support path. |
| Restore finds no transaction | Show a clear result; do not overwrite an existing backend trial or valid entitlement. |
| Restore finds transaction for another account | Apply the same mismatch policy as a new purchase. |
| Purchase blocked by backend flag or unavailable App Store product | Hide/disable Continue, explain availability, retain plan information and retry action. |
| App Store product price differs from backend or cached design price | Use StoreKit price and offer terms; do not show a stale savings percentage or hardcoded charge amount. |
| Trial ends while purchase is pending | Follow actual entitlement; pending alone does not extend trial unless an explicit backend policy says so. |
| Backend trial and Apple introductory trial both configured | Resolve to one offer policy before launch; do not promise “charged today” if Apple will actually start a free trial. |
| Auto-renew switched off | Keep access until verified paid-through date, then move to expired unless renewed. |
| Billing retry | Continue access only during a verified Apple grace period or an explicit separate backend grace policy. Show payment-method action. |
| Refund, revocation, or plan change | Recompute entitlement and qualifying paid service; prevent double subscriptions in the same group; update camera progress. |
| Six-month / annual prepayment | Define whether ownership accrues over elapsed paid service or immediately for prepaid months; backend must apply one rule consistently. |
| Trial or paid access ends; clips retained seven days | Backend sets deletion date and enforces retention. Re-subscription before deletion restores access; after deletion cannot promise restoration. |
| Camera return is due but user re-subscribes | Recompute return obligation; do not keep showing an obsolete return deadline. |
| Return deadline passes | Show overdue and support path; no automatic camera charge without separately authorized payment. |
| Camera label, shipping, or payment fails | Keep obligation open, show retry/support, and record each attempt; mark owned only after confirmed physical payment or paid-month rule. |
| Multiple cameras or device transfer | Track paid months and return/ownership **per camera**, including transfer history; never use one global progress bar for all devices. |
| Offline or backend unavailable | Show last known data as stale; disable actions requiring fresh eligibility; never infer paid access from a dummy progress value. |

## Product decisions needed before implementation

1. Is the 30-day trial managed by Overvak, or is it the Apple introductory offer? The local `.storekit` catalog currently has a one-month Apple free trial on all three products.
2. Does a six-month or annual prepayment count toward camera ownership immediately, or only as paid service time elapses? How do refunds affect credit?
3. What exact event starts the 14-day return clock: trial end, paid access end, or a later explicit camera notice? Can reactivation cancel the obligation?
4. Is “Keep My Camera” offered, at what **real** price/currency, and through which physical-goods payment provider? The prototype's `$25` is not configured in its rules.
5. What does “Save Plan” do at trial end: reminder only, or a guided return to the Apple sheet? It cannot silently subscribe the user.
6. How long should the `reactivated` success banner remain, and what threshold makes `trial-ending` appear?

## Current implementation gap

The mobile app has StoreKit product fetching, native `requestPurchase`, server verification, and restore scaffolding. Its current backend membership shape does not provide all dates and camera/return fields above; the live Plans screen still uses preview trial data for several display paths. The last observed live mobile policy returned string product IDs and `purchases_allowed: false`. This document is the target contract and behavior to implement across iOS and backend.

## Apple references

- [App Review Guidelines: IAP for digital features and other payment methods for physical goods](https://developer.apple.com/app-store/review/guidelines/)
- [StoreKit localized product price](https://developer.apple.com/documentation/storekit/product/displayprice)
- [App account token](https://developer.apple.com/documentation/appstoreserverapi/appaccounttoken)
- [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- [App Store Server Notifications V2](https://developer.apple.com/documentation/appstoreservernotifications/receiving-app-store-server-notifications)
- [Apple notification delivery and recovery](https://developer.apple.com/documentation/AppStoreServerNotifications/responding-to-app-store-server-notifications)
- [Billing retry and grace notification types](https://developer.apple.com/documentation/AppStoreServerNotifications/notificationType)