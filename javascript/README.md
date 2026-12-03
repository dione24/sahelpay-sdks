# SahelPay SDK for JavaScript/TypeScript

SDK officiel pour intégrer les paiements SahelPay (Orange Money, Mali) dans vos applications JavaScript/TypeScript côté serveur. Documentation : https://docs.sahelpay.ml

## Installation

```bash
npm install @sahelpay/sdk
```

Le SDK utilise `fetch` global (Node.js 18+).

## Démarrage rapide

```typescript
import SahelPay from "@sahelpay/sdk";

const sahelpay = new SahelPay({
  secretKey: process.env.SAHELPAY_SECRET_KEY!, // sk_test_... ou sk_live_...
});

const payment = await sahelpay.payments.create({
  amount: 5000,
  currency: "XOF",
  payment_method: "ORANGE_MONEY", // seul moyen de paiement
  description: "Commande #123",
  client_reference: "order-123",
  return_url: "https://votre-site.com/merci?order=order-123",
  idempotency_key: "order-123",
});

console.log(payment.id);
console.log(payment.redirect_url); // checkout SahelPay (hosted_checkout: true par défaut)
```

Points clés :

- **Orange Money est le seul moyen de paiement** ; tout autre `provider` / `payment_method` est rejeté (`400`).
- `X-Idempotency-Key` est obligatoire côté API. Passez `idempotency_key` (stable, liée à votre commande) ; sinon le SDK en génère une aléatoire à chaque appel, ce qui ne protège pas des doublons lors d'un retry.
- Après un paiement confirmé, le client est renvoyé automatiquement vers `return_url` (HTTPS, hors domaines SahelPay).

## Sandbox et production

La base URL est `https://api.sahelpay.ml` dans tous les cas ; la clé détermine le mode.

- **Sandbox** (`sk_test_...`) : gratuite et illimitée, sans compte Orange Money.
- **Production** (`sk_live_...`) : KYC validé, [compte Orange Money](https://docs.sahelpay.ml/guides/orange-account) connecté et validé, offre payée (abonnement mensuel), puis accès production accordé par SahelPay. L'argent arrive directement sur votre compte Orange Money. Aucune commission SahelPay, aucun plafond SahelPay sur le volume encaissé.

## Tests

Deux options, réservées aux clés de test :

- `mock: true` → simulateur SahelPay, aucun appel opérateur. Statut final selon le montant : `4000` réussi, `4001` échoué, `4002` en attente, `4003` erreur opérateur.
- `sandbox: true` → environnement de test d'Orange.

```typescript
const payment = await sahelpay.payments.create({
  amount: 4000,
  payment_method: "ORANGE_MONEY",
  hosted_checkout: false, // la simulation démarre à l'initiation
  mock: true,
});

const { status } = await sahelpay.payments.checkStatus(payment.id);
console.log(status); // SUCCESS

await sahelpay.webhooks.test(); // envoie webhook.test vers l'URL configurée
```

## API Reference

### Paiements

```typescript
const result = await sahelpay.payments.checkStatus(payment.id);
console.log(result.status); // 'INITIATED' | 'PENDING' | 'SUCCESS' | 'FAILED' | 'EXPIRED'

const p = await sahelpay.payments.retrieve(payment.id);       // GET /v1/payments/{id}/status
const byOrder = await sahelpay.payments.search("order-123");  // null si introuvable
const details = await sahelpay.payments.details(payment.id);  // montants, client, URLs
await sahelpay.payments.reconcile(payment.id);                // revérifier auprès d'Orange
const final = await sahelpay.payments.poll(payment.id);       // attendre un statut final
```

> `payments.list()` lit `GET /v1/payments/history`, qui ne contient pas les paiements créés via `POST /v1/payments`.

### Liens de paiement

```typescript
const link = await sahelpay.paymentLinks.create({
  name: "Formation React",
  fixed_amount: 25000, // prix imposé (amount_mode FIXED)
  success_redirect_url: "https://votre-site.com/merci",
});

console.log(link.url); // https://pay.sahelpay.africa/<slug>

const links = await sahelpay.paymentLinks.list();
await sahelpay.paymentLinks.deactivate(link.id);
const { qr_code } = await sahelpay.paymentLinks.qrCode(link.slug);
```

### Webhooks

```typescript
import express from "express";

app.post("/webhook", express.raw({ type: "application/json" }), (req, res) => {
  const signature = req.headers["x-sahelpay-signature"] as string;

  try {
    const event = sahelpay.webhooks.constructEvent(
      req.body.toString("utf8"),
      signature,
      process.env.SAHELPAY_WEBHOOK_SECRET!
    );

    switch (event.event) {
      case "payment.success":
        // Mettre à jour la commande (data.client_reference)
        break;
      case "payment.failed":
      case "payment.expired":
        break;
    }

    res.json({ received: true });
  } catch {
    res.status(400).send("Webhook Error");
  }
});
```

Événements émis : `payment.success`, `payment.failed`, `payment.pending`, `payment.expired`, `payment.updated`, `invoice.created`, `invoice.paid`, `subscription.payment_due`, `subscription.renewed`, `subscription.cancelled`, `webhook.test`.

### Billing 1.3.0 — abonnements clients / customer subscriptions

```typescript
const plan = await sahelpay.plans.create({ name: 'Premium TEST', amount: 4000, interval: 'MONTHLY' });
const checkout = await sahelpay.subscriptions.createWithPayment({
  plan_id: plan.id,
  customer_external_ref: 'test_user_PLACEHOLDER',
  external_ref: 'test_checkout_PLACEHOLDER',
  idempotency_key: 'test_checkout_PLACEHOLDER',
});
const current = await sahelpay.subscriptions.retrieve(checkout.subscription.id);
const { invoices, pagination } = await sahelpay.invoices.list({ subscription_id: current.id, limit: 20, offset: 0 });
const { customers } = await sahelpay.customers.list({ search: 'test_user_PLACEHOLDER', page: 1, limit: 20 });
await sahelpay.subscriptions.cancel(current.id);
```

`customer_phone` est facultatif si une autre identité est fournie (`customer_id`,
`customer_external_ref`, `customer_email`). Quatre fréquences : WEEKLY, MONTHLY,
QUARTERLY, YEARLY. `trial_end` explicite crée un essai : `invoice` et `payment_link`
sont alors **null**. `current_period_start/end`, `trial_end`, `updated_at` et
`livemode` sont disponibles via GET canonique ; les anciennes périodes peuvent être null.
**Le statut de création seul ne prouve pas un paiement** : relisez le GET canonique
(ACTIVE = période payée courante, TRIALING = essai), la facture et la période. Un webhook est un signal de relecture, à dédupliquer sur `event.id`.

`idempotency_key` devient l'en-tête `X-Idempotency-Key` : depuis le backend #215,
les six créations Billing sont rejouables durablement avec la même clé et le même corps.
Une clé réutilisée avec un autre corps donne `409 IDEMPOTENCY_KEY_REUSED`.
Sans clé, `external_ref` conserve sa garantie sur checkout/import seulement. Import d'une période courante :
`subscriptions.import({plan_id, external_ref, customer_external_ref, current_period_start, current_period_end})`.
Les méthodes factures sont `create`, `retrieve`, `list`, `open`, `void`, `generatePaymentLink`.

Phone is optional with another customer identity. Explicit trials return null invoice
and payment link. A creation status alone never proves payment; canonical ACTIVE denotes a current paid period. Verify signed raw-body events,
deduplicate event IDs, then retrieve canonical subscription/invoice state. Billing
uses manual Orange Money renewal, no automatic debit. See the bilingual guide and
lifecycle diagram: https://docs.sahelpay.ml/guides/subscriptions

### Customer Portal

```typescript
const session = await sahelpay.portal.createSession({
  customer_phone: process.env.SAHELPAY_TEST_CUSTOMER_PHONE!, // Téléphone de test autorisé par le propriétaire
  return_url: "https://votre-site.com/compte",
});
// Rediriger le client vers session.url
```

## Helpers à éviter

L'argent de vos ventes arrive directement sur votre compte Orange Money : SahelPay ne détient pas de solde pour vous. Ces helpers restent dans le SDK pour ne pas casser les intégrations existantes, mais ne doivent plus être utilisés.

| Helper | Raison |
| --- | --- |
| `withdrawals.*` | Déprécié : plus de solde chez SahelPay, donc rien à retirer |
| `payouts.*` | Déprécié : pas de reversement, SahelPay ne détient pas vos fonds |
| `refunds.*` | Déprécié : remboursez vos clients depuis votre compte Orange Money |
| `secureOrders.*` | Déprécié : paiement sécurisé non disponible (`SECURE_ORDERS_UNAVAILABLE`) |
| `items` (paiements), `product_id` (liens) | Déprécié : programme Partenaires SPAY fermé (`PARTNER_PROGRAMME_CLOSED`) |
| `hasCapability()` & co. | Table statique non fiable : seul Orange Money |
| `GatewayEventSource` / `useGatewayStream()` | Retiré de l'export public (flux admin SahelPay) |

## Gestion des erreurs

```typescript
import { SahelPayError } from "@sahelpay/sdk";

try {
  await sahelpay.payments.create({ /* ... */ });
} catch (error) {
  if (error instanceof SahelPayError) {
    console.error(error.code, error.statusCode, error.message);

    switch (error.code) {
      case "PAID_SUBSCRIPTION_REQUIRED":
        // Offre SahelPay non payée ou expirée
        break;
      case "ORANGE_ACCOUNT_REQUIRED":
        // Compte Orange Money pas encore connecté ou validé
        break;
      case "PAYMENT_RECREATE_REQUIRED":
        // Paiement créé avant la connexion du compte Orange : en créer un nouveau
        break;
      case "IDEMPOTENCY_KEY_REQUIRED":
        break;
    }
  }
}
```

## TypeScript

```typescript
import SahelPay, {
  Payment,
  PaymentLink,
  CreatePaymentParams,
  SahelPayConfig,
} from "@sahelpay/sdk";
```

## Support

- Documentation : https://docs.sahelpay.ml
- Email : support@sahelpay.africa
- GitHub Issues : https://github.com/dione24/sahelpay-sdks/issues

## License

MIT

La version Billing 1.3.0 est publiée sur npm (3 décembre 2026) : `npm install @sahelpay/sdk@^1.3.0`.

### Cycle Billing après backend #214

Le GET canonique distingue `ACTIVE` (période payée) et `TRIALING` (essai). Une
création d’essai conserve sa réponse historique ACTIVE avec trial_end : relire
le GET. Après l’échéance payée, trois jours de grâce puis access_status EXPIRED ;
status reste PAST_DUE pour le règlement. Aucun jour de grâce après un essai.
`subscription.cancelled` signale l’annulation immédiate avec un event.id stable.
Les nouveaux champs SDK sont facultatifs pour les anciens serveurs.
Voir le guide Billing pour l’ancre UTC et les frontières temporelles.

Canonical GET now distinguishes paid ACTIVE from TRIALING. Paid grace lasts
three days; access_status becomes EXPIRED while status remains collectable
PAST_DUE. Trials have no grace. Historical trial creation still returns ACTIVE
with trial_end; retrieve the canonical snapshot before access decisions. New
fields remain optional for older servers; subscription.cancelled signals
immediate cancellation with a stable event ID.

### Preview de relance (backend #221)

Lecture seule : JS `subscriptions.previewReminder(applicationId, subscriptionId)`,
Python `subscriptions.preview_reminder(application_id, subscription_id)`,
PHP `subscriptions->previewReminder($applicationId, $subscriptionId)`.
Clé déjà enregistrée et portée application/mode requises (401 sinon, sans migration
ou modification de clé). TEST prévisualise sans envoi. `email` peut être null ;
`would_send` reste une prévision, le GET n'envoie jamais. Mode livré `desactive`,
WhatsApp désactivé et consentement requis ; aucun lien créé ni activation SDK.
