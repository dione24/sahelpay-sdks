# Changelog

## À venir (1.4.1)

- Export public de `ErrorCodes` et du type `ErrorCode` (en 1.4.0 les nouveaux codes sont
  dans les sources mais pas exportés : comparez `error.code` à la chaîne, comme dans le README).

## 1.4.0 — 2026-12-04

Modèle du 3 décembre 2026 : l'argent arrive directement sur le compte Orange Money
du marchand, abonnement mensuel sans commission.
- `Payment` : champs `settlement_mode`, `funds_held_by_sahelpay` et
  `commission_collection` (`NONE` en encaissement direct).
- `ErrorCodes` : `ORANGE_ACCOUNT_REQUIRED`, `ORANGE_ACCOUNT_INACTIVE`,
  `PAYMENT_RECREATE_REQUIRED`, `PAID_SUBSCRIPTION_REQUIRED`,
  `DIRECT_SETTLEMENT_REFUND_UNSUPPORTED`, `SECURE_ORDERS_UNAVAILABLE`,
  `PARTNER_PROGRAMME_CLOSED`, `IDEMPOTENCY_KEY_REQUIRED`.
- `withdrawals`, `payouts`, `refunds`, `secureOrders` marqués dépréciés (plus de solde
  chez SahelPay). Conservés pour ne pas casser les intégrations existantes.
- Table des fonctions : `withdrawals` à `false`, `customer_portal` à `true`.
- README npm au nouveau modèle. Aucun changement d'appel HTTP.

## 1.3.0 — 2026-10-30

- Add canonical trial/access/grace/calendar fields and subscription.cancelled.
- Add read-only application-scoped reminder preview, nullable email rendering,
  existing-key authentication and TEST-only preview semantics; no sends or activation.
- Add take/cursor SQL pagination across Billing lists, preserving existing returns;
  JS plans.listPage / Python plans.list_page expose outer pagination.
- Document persistent creation idempotency and nullable settled send-link replays.
- Validate all Billing OpenAPI operation bodies/responses and shared fixtures.
- Keep 1.2.0 tags immutable. Published on npm on 2026-12-03.

## 1.2.0 — 2026-10-30

- Synchronize Billing with backend main: optional phone, customer external/email identity,
  four plan intervals, explicit trials, nullable periods, canonical GET and period import.
- Add invoice create/read/list/open/void/payment-link helpers and preserve pagination.
- Support X-Idempotency-Key on Billing creation helpers; document actual replay guarantees.
- Type Billing webhook payloads, preserve mode, retain timestamped raw-body HMAC verification.
- Add source-derived response fixtures and OpenAPI/type drift checks.
- Document ACTIVE ≠ paid and TEST-mode integration without invented customer contacts.
