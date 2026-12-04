# Changelog

## JavaScript 1.4.1 — 2026-12-04

Le paquet `@sahelpay/sdk` exporte `ErrorCodes` et le type `ErrorCode`.
Le point d’entrée `@sahelpay/sdk/merchant` se charge en ESM sous Node.js.

## 1.4.0 — 2026-12-04

Modèle du 3 décembre 2026 : l'argent arrive directement sur le compte Orange Money du
marchand (abonnement mensuel, aucune commission SahelPay). JavaScript : champs
`settlement_mode`, `funds_held_by_sahelpay`, `commission_collection` (`NONE`), nouveaux
`ErrorCodes` (`ORANGE_ACCOUNT_REQUIRED`, `PAYMENT_RECREATE_REQUIRED`,
`PAID_SUBSCRIPTION_REQUIRED`…), `withdrawals` / `payouts` / `refunds` / `secureOrders`
dépréciés. JavaScript, Python, PHP : table des fonctions avec `withdrawals` à `false` et
`customer_portal` à `true`. Aucun changement d'appel HTTP. Publié sur npm (JavaScript) ;
Python et PHP restent installés depuis le dépôt.

## 1.3.0 — 2026-10-30

- Add canonical trial/access/grace/calendar fields and subscription.cancelled.
- Add read-only application-scoped reminder preview, nullable email rendering,
  existing-key authentication and TEST-only preview semantics; no sends or activation.
- Add take/cursor SQL pagination across Billing lists, preserving existing returns;
  JS plans.listPage / Python plans.list_page expose outer pagination.
- Document persistent creation idempotency and nullable settled send-link replays.
- Validate all Billing OpenAPI operation bodies/responses and shared fixtures.
- Keep 1.2.0 tags immutable. Source release only until registry access is restored.

## JavaScript, Python, PHP 1.2.0 — 2026-10-30

Billing contract sync: optional phone, external reference/email identities, trials,
periods, canonical subscription GET/import, invoices and pagination. Billing creation
accepts idempotency headers; backend-specific guarantees are documented. Typed Billing
webhook payloads retain signed raw-body verification and event mode. Unit fixtures,
OpenAPI/type contract checks and bilingual Mintlify guide included. PHP requires 8.1+
(the pre-existing HTTP client uses `never`). Python/PHP remain source installs until
registry credentials and compatible package registration are configured.
