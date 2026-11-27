# Plans, Apple payment, and camera flow

Founder review · 27 November 2026 · **Proposed flow, not a description of a finished integration.**

## The whole journey

```mermaid
flowchart TD
    A[Open Plans] --> B[Load account status and allowed product IDs from backend]
    B --> C{Account access}
    C -->|Trial| T[Show days left, progress, and plans]
    C -->|Paid access| P[Show plan, renewal status, and camera progress]
    C -->|No access| X[Show plans, clip deadline, and camera obligation]
    B --> K[Load localized products and prices from Apple StoreKit]
    K -->|Unavailable| KU[Show price as dash; disable checkout; allow retry]
    K -->|Available| T
    K -->|Available| X

    T -->|Save Plan| SP[Backend saves preference; no Apple charge]
    T -->|Subscribe Now| I
    X -->|Choose plan| I[Backend checks eligibility and returns account token]
    I -->|Purchases disabled or product unavailable| STOP[Explain and stop checkout]
    I -->|Allowed| S[App opens native Apple purchase sheet]
    S -->|User cancelled| U[Return to current status; no entitlement change]
    S -->|Pending approval| Q[Show pending; wait for Apple update]
    S -->|Store error| E[Reconcile status; then show retry if still unpaid]
    S -->|Signed transaction| V[Send signed transaction to backend]
    Q -->|Approved later, even after app closes| V
    Q -->|Declined| E
    V -->|Verification unavailable| VR[Keep transaction for retry; reconcile on reopen]
    VR --> V
    V -->|Belongs to another account| MM[Show mismatch; do not move ownership automatically]
    V -->|Valid and matched| G[Backend records transaction and grants entitlement]
    G --> F[App finishes transaction and refreshes Plans]

    P -->|Manage Subscription| AS[Open Apple's subscription management]
    AS --> N[Apple server notifications and status checks]
    G --> N
    N -->|Renewed or recovered| P
    N -->|Renewal switched off| RO[Access continues to paid-through date]
    RO -->|Paid-through date reached| X
    N -->|Billing failure with grace| BG[Show billing warning; access continues until grace ends]
    N -->|Billing failure without grace or grace ended| X
    N -->|Refund or revocation| R[Recompute access and paid-month credit]
    R --> X
    N -->|Expired| X

    P --> CAM[Backend computes per-camera paid-month progress]
    X --> CAM
    CAM -->|Six qualifying paid months| OWN[Camera owned; no return action]
    CAM -->|Access ended before ownership| RET[Return required with deadline]
    RET -->|Return requested| LABEL[Backend creates label or support request]
    RET -->|Deadline passed| LATE[Show overdue; no automatic charge]
    RET -->|Keep camera| PHY[Separate physical-goods checkout]
    PHY -->|Payment confirmed by provider| OWN
    PHY -->|Failed or abandoned| RET
```

**Key:** Apple collects the subscription payment through StoreKit. The backend decides access only after verifying Apple-signed data. A camera purchase, if offered, uses a separate physical-goods payment flow. The backend never displays or completes the native Apple subscription sheet.

## How the 14 designs are selected

These are **views**, not 14 mutually exclusive database states. The account may have an active subscription and an owned camera at the same time. `pending`, `failed`, and `mismatch` describe the purchase attempt; `return-required` and `return-overdue` describe a camera obligation.

```mermaid
flowchart TD
    A[Verified backend account snapshot] --> B{Purchase attempt overlay?}
    B -->|Pending Apple approval| P[pending]
    B -->|Definite store failure| F[failed]
    B -->|Apple transaction tied to other account| M[mismatch]
    B -->|None| C{Entitlement active?}
    C -->|Trial| D{Trial ending threshold reached?}
    D -->|No| T[trial]
    D -->|Yes| TE[trial-ending]
    C -->|Paid| E{Subscription condition}
    E -->|Normal| AC[active]
    E -->|Auto-renew disabled| RO[renewal-off]
    E -->|Billing retry with active grace| BR[billing-retry]
    E -->|Recently recovered| RE[reactivated banner on active]
    C -->|No| N{Prior access type}
    N -->|Trial ended| TX[trial-expired]
    N -->|Paid term ended| EX[expired]
    TX --> CA{Camera return obligation?}
    EX --> CA
    CA -->|Due| RR[return-required section]
    CA -->|Overdue| RD[return-overdue section]
    CA -->|Owned| OW[owned section]
    AC --> CP[Show per-camera progress or owned section]
    RO --> CP
    BR --> CP
    RE --> CP
```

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