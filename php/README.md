# SahelPay PHP SDK

SDK PHP officiel pour intégrer les paiements SahelPay (Orange Money, Mali) dans vos applications PHP 8.1+ et Laravel. Documentation : [docs.sahelpay.ml](https://docs.sahelpay.ml)

## Installation

Le paquet `sahelpay/sahelpay-php` n'est pas encore publié sur Packagist. Installez-le depuis ce dépôt (path repository) :

```json
{
  "repositories": [{ "type": "path", "url": "../sahelpay-sdks/php" }]
}
```

```bash
composer require sahelpay/sahelpay-php:"*"
```

## Initialisation

```php
<?php

use SahelPay\SahelPay;

// Clé secrète seule
$sahelpay = new SahelPay(getenv('SAHELPAY_SECRET_KEY'));

// Depuis l'environnement (SAHELPAY_SECRET_KEY, SAHELPAY_PUBLIC_KEY, SAHELPAY_WEBHOOK_SECRET)
$sahelpay = SahelPay::fromEnv();

// Avec options
$sahelpay = new SahelPay(
    'sk_live_xxx',
    null,
    [
        'webhook_secret' => 'whsec_xxx', // requis pour vérifier les webhooks
        'timeout' => 30,
    ]
);
```

La base URL est `https://api.sahelpay.ml` en sandbox comme en production : la clé (`sk_test_...` / `sk_live_...`) détermine le mode.

## Sandbox et production

- **Sandbox** (`sk_test_...`) : gratuite et illimitée, sans compte Orange Money.
- **Production** (`sk_live_...`) : KYC validé, [compte Orange Money](https://docs.sahelpay.ml/guides/orange-account) connecté et validé, offre payée (abonnement mensuel), puis accès production accordé par SahelPay. L'argent arrive directement sur votre compte Orange Money. Aucune commission SahelPay, aucun plafond SahelPay sur le volume encaissé.

## Paiements Orange Money

**Orange Money est le seul moyen de paiement** ; tout autre `provider` est rejeté (`400`).

### Initier un paiement

```php
$payment = $sahelpay->payments->initiate([
    'amount' => 5000,
    'provider' => 'ORANGE_MONEY',
    'customer_phone' => '+22370123456',
    'customer_name' => 'Amadou Diallo',
    'description' => 'Achat T-shirt',
    'client_reference' => 'ORD-12345',
    'return_url' => 'https://votresite.ml/merci?order=ORD-12345',
    'idempotency_key' => 'ORD-12345', // obligatoire côté API : toujours la fournir
]);

echo $payment->id;
header('Location: ' . $payment->redirect_url); // checkout SahelPay (hosted_checkout true par défaut)
```

- `X-Idempotency-Key` est obligatoire côté API. Sans `idempotency_key`, le SDK génère une clé aléatoire à chaque appel : un retry créerait alors un second paiement. Passez une clé stable liée à votre commande.
- Après un paiement confirmé, le client est renvoyé automatiquement vers `return_url` (HTTPS, hors domaines SahelPay).

### Vérifier le statut

```php
$status = $sahelpay->payments->verify($payment->id); // GET /v1/payments/{id}/status

switch ($status->status) {
    case 'SUCCESS': echo "Paiement réussi"; break;
    case 'PENDING':
    case 'INITIATED': echo "En attente de validation client"; break;
    default: echo "Paiement non abouti ({$status->status})"; // FAILED, EXPIRED
}

$byOrder = $sahelpay->payments->search('ORD-12345'); // par client_reference
$details = $sahelpay->payments->details($payment->id);
$sahelpay->payments->reconcile($payment->id);
```

> `payments->all()` / `transactions->all()` lisent `GET /v1/payments/history`, qui ne contient pas les paiements créés via `POST /v1/payments`.

## Tests

Deux options, réservées aux clés de test :

- `'mock' => true` → simulateur SahelPay, aucun appel opérateur. Statut final selon le montant : `4000` réussi, `4001` échoué, `4002` en attente, `4003` erreur opérateur.
- `'sandbox' => true` → environnement de test d'Orange.

```php
$payment = $sahelpay->payments->initiate([
    'amount' => 4000,
    'provider' => 'ORANGE_MONEY',
    'customer_phone' => '+22370123456',
    'hosted_checkout' => false, // la simulation démarre à l'initiation
    'mock' => true,
    'idempotency_key' => 'test-4000-1',
]);

echo $sahelpay->payments->verify($payment->id)->status; // SUCCESS

$sahelpay->webhooks->test(); // envoie webhook.test vers l'URL configurée
```

## Liens de paiement

```php
$link = $sahelpay->paymentLinks->create([
    'name' => 'Formation DevOps',
    'fixed_amount' => 25000, // prix imposé (amount_mode FIXED)
    'description' => 'Cours complet DevOps',
    'max_uses' => 50,
]);

echo $sahelpay->paymentLinks->getUrl($link->slug); // https://pay.sahelpay.africa/<slug>

$qr = $sahelpay->paymentLinks->qrCode($link->slug);
echo $qr->qr_code;
```

## Webhooks

```php
<?php

use SahelPay\Exceptions\WebhookSignatureException;

$payload = file_get_contents('php://input'); // corps brut
$signature = $_SERVER['HTTP_X_SAHELPAY_SIGNATURE'] ?? '';

try {
    $event = $sahelpay->webhooks->constructEvent($payload, $signature); // utilise webhook_secret
} catch (WebhookSignatureException $e) {
    http_response_code(401);
    exit('Invalid signature');
}

switch ($event->getType()) {
    case 'payment.success':
        $orderRef = $event->getReferenceId(); // client_reference (ou id du paiement)
        // Marquer la commande comme payée
        break;
    case 'payment.failed':
    case 'payment.expired':
        break;
}

http_response_code(200);
echo json_encode(['received' => true]);
```

Événements émis : `payment.success`, `payment.failed`, `payment.pending`, `payment.expired`, `payment.updated`, `invoice.created`, `invoice.paid`, `subscription.payment_due`, `subscription.renewed`, `subscription.cancelled`, `webhook.test`. Aucun `payout.*`, `refund.*` ni `payment.cancelled`.

## Intégration Laravel

```bash
php artisan vendor:publish --provider="SahelPay\Laravel\SahelPayServiceProvider"
```

```env
SAHELPAY_SECRET_KEY=sk_live_xxx
SAHELPAY_WEBHOOK_SECRET=whsec_xxx
```

Le service provider enregistre `SahelPay\SahelPay` en singleton : injectez-le.

```php
use Illuminate\Http\Request;
use SahelPay\SahelPay;
use SahelPay\Exceptions\WebhookSignatureException;

class WebhookController extends Controller
{
    public function handle(Request $request, SahelPay $sahelpay)
    {
        try {
            $event = $sahelpay->webhooks->constructEvent(
                $request->getContent(),                       // jamais $request->all()
                $request->header('X-SahelPay-Signature', '')
            );
        } catch (WebhookSignatureException $e) {
            return response('Invalid signature', 401);
        }

        if ($event->getType() === 'payment.success') {
            Order::where('reference', $event->getReferenceId())->first()?->markAsPaid();
        }

        return response()->json(['received' => true]);
    }
}
```

## Gestion des erreurs

```php
use SahelPay\Exceptions\AuthenticationException;
use SahelPay\Exceptions\ValidationException;
use SahelPay\Exceptions\ApiException;

try {
    $payment = $sahelpay->payments->initiate([...]);
} catch (AuthenticationException $e) {
    // 401 : clé invalide, clé live sans accès production
} catch (ValidationException $e) {
    // 400 / 422 : getErrorCode() = error.code (BAD_REQUEST, VALIDATION_ERROR, …)
    print_r($e->getErrors()); // error.details
} catch (ApiException $e) {
    // 403 (accès production, offre, compte Orange Money), 409, 503…
    echo $e->getErrorCode() . ' - ' . $e->getMessage();
    echo $e->getHttpStatus();
}
```

## Ressources dépréciées

L'argent de vos ventes arrive directement sur votre compte Orange Money : SahelPay ne détient pas de solde pour vous. Ces ressources restent dans le SDK pour ne pas casser les intégrations existantes, mais ne doivent plus être utilisés.

| Ressource | Raison |
| --- | --- |
| `withdrawals` | Plus de solde chez SahelPay, donc rien à retirer |
| `payouts` | Pas de reversement : SahelPay ne détient pas vos fonds |
| `refunds` | Remboursez vos clients depuis votre compte Orange Money |
| `secureOrders` | Paiement sécurisé non disponible (`SECURE_ORDERS_UNAVAILABLE`) |
| `items` (paiements), `product_id` (liens) | Programme Partenaires SPAY fermé (`PARTNER_PROGRAMME_CLOSED`) |

## Support

- **Documentation** : [https://docs.sahelpay.ml](https://docs.sahelpay.ml)
- **Dashboard** : [https://app.sahelpay.ml](https://app.sahelpay.ml/dashboard)
- **Email** : support@sahelpay.africa

## Licence

MIT License - voir [LICENSE](LICENSE) pour plus de détails.

## Billing 1.3.0

```php
$result = $sahelpay->subscriptions->createWithPayment([
    'plan_id' => 'PLAN_ID', 'customer_external_ref' => 'test_user_PLACEHOLDER',
    'external_ref' => 'test_checkout_PLACEHOLDER', 'idempotency_key' => 'test_checkout_PLACEHOLDER',
]);
$current = $sahelpay->subscriptions->retrieve($result->getData()['subscription']['id']);
$page = $sahelpay->invoices->all(['subscription_id' => $current->id, 'limit' => 20, 'offset' => 0]);
// $page->getData(), $page->getRawData()['pagination']
```

Le téléphone est facultatif avec une autre identité client. `trial_end` crée un essai
avec facture/lien null ; les périodes peuvent être null pour les anciennes lignes.
Le statut de création seul ne prouve pas un paiement : le GET canonique distingue
ACTIVE payé et TRIALING en essai ; relire abonnement/facture avant les droits payés. Les clés
`idempotency_key` passent en header : les six créations Billing sont dédupliquées
durablement par clé/corps (409 IDEMPOTENCY_KEY_REUSED si le corps change). Sans clé,
seuls checkout/import gardent leur référence naturelle. Les listes acceptent take/cursor ;
page/limit clients et limit/offset factures restent disponibles. Guide français/anglais :
https://docs.sahelpay.ml/guides/subscriptions

Phone is optional with another identity. Trial checkouts have no invoice/payment
link. A creation status is not payment proof; canonical ACTIVE is a current paid period. Verify signatures, deduplicate event IDs and
retrieve canonical state. Manual Orange Money renewal only, no automatic debit.

PHP conserve les tableaux et Response ; les types statiques Billing sont fournis dans `SahelPay\BillingTypes` (PHPStan). `getBillingData()` expose les charges utiles Billing vérifiées via `constructEvent()`.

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
