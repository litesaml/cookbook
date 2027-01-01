---
sidebar_position: 3
title: Authentication response
---

After authenticating the user, the IdP sends an `AuthnResponse` to the SP's ACS endpoint. The SP then reads the response to retrieve the user's identity and attributes.

## IdP: send an AuthnResponse

Call `sendAuthnResponse()` with the target `Sp` descriptor and a `ContextList` of `Attribute` objects representing the user's identity:

```php
use Litesaml\Models\Messages\Context\Attribute;
use Litesaml\Models\Messages\Context\ContextList;

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new Attribute('email',       ['user@example.com']),
    new Attribute('displayName', ['Jane Doe']),
    new Attribute('groups',      ['admins', 'editors']),
));
```

The response uses the SP's ACS binding (HTTP-POST). The IdP's assertion is signed automatically if `$idp->signing` is configured with a `PrivateKey`.

To send encrypted attributes (so only the SP with the matching private key can read them), see [Encrypt assertion](../security/encrypt-assertion).

### Answering a request

Pass the ID of the `AuthnRequest` you answer, read from `handleAuthnRequest()`, so the SP can match the response to its request:

```php
use Litesaml\Models\Messages\Context\InResponseTo;

$authnRequest = $idpWrapper->handleAuthnRequest($request);

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new InResponseTo($authnRequest->id),
    new Attribute('email', ['user@example.com']),
));
```

### What the assertion contains

Since 6.0, the assertion is bound to the SP and limited in time, so that SPs can validate it:

- `Conditions`: `NotBefore`, `NotOnOrAfter`, and an `AudienceRestriction` with the SP entity ID;
- a bearer `SubjectConfirmationData`: `Recipient` (the SP ACS URL), `NotOnOrAfter`, and `InResponseTo` when given;
- an `AuthnStatement`: `AuthnInstant` and `SessionIndex` (from a `SessionIndex` context, or generated).

Assertions are valid for 300 seconds. Change it with an `AssertionLifetime` context:

```php
use Litesaml\Models\Messages\Context\AssertionLifetime;

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new AssertionLifetime(120),
    new Attribute('email', ['user@example.com']),
));
```

### Setting the NameID

Add a `NameId` context to populate the assertion's `Subject`/`NameID` — useful to honor a format the SP requested via `NameIDPolicy` (see [Authentication request](./authn-request)):

```php
use Litesaml\Models\Messages\Context\NameId;

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new NameId('user@example.com', 'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress'),
    new Attribute('displayName', ['Jane Doe']),
));
```

## SP: receive an AuthnResponse

At your ACS endpoint, call `handleAuthnResponse()` with a `Validate` context holding the IdP descriptor. The context is required: the response is only returned once it has passed every check (see [What is checked](#what-is-checked)).

```php
use Litesaml\Models\Messages\Context\ContextList;
use Litesaml\Models\Messages\Context\InResponseTo;
use Litesaml\Models\Messages\Context\Validate;

// $request is the PSR-7 ServerRequestInterface at your ACS endpoint
$authnResponse = $spWrapper->handleAuthnResponse($request, new ContextList(
    new Validate($idp),                                  // $idp->signing must hold the IdP certificate
    new InResponseTo($session->get('saml_request_id')),  // the RequestId of your AuthnRequest
));
```

Keep the ID of the request when you send it, see [Authentication request](./authn-request#matching-the-response-to-the-request). `handleAuthnResponse()` requires either `InResponseTo` or `AllowUnsolicited`.

### IdP-initiated SSO

A response that answers no request (the user started from the IdP portal) is rejected by default, as it exposes the SP to login CSRF. To accept it, pass `AllowUnsolicited`, ideally with a `ReplayStore`:

```php
use Litesaml\Models\Messages\Context\AllowUnsolicited;

$authnResponse = $spWrapper->handleAuthnResponse($request, new ContextList(
    new Validate($idp),
    new AllowUnsolicited(),
    new ReplayStore($idStore),
));
```

Combine it with `InResponseTo` on an endpoint that serves both flows. A response that answers a request this endpoint does not know is always rejected.

### Checking the status

```php
if (!$authnResponse->isSuccess()) {
    // Authentication failed — inspect $authnResponse->status
}
```

The `status` property is a `Litesaml\Enums\Status` enum:

| Case | SAML status code | Meaning |
|---|---|---|
| `SUCCESS` | `urn:oasis:names:tc:SAML:2.0:status:Success` | Authentication succeeded |
| `REQUESTER` | `urn:oasis:names:tc:SAML:2.0:status:Requester` | Error on the SP side |
| `RESPONDER` | `urn:oasis:names:tc:SAML:2.0:status:Responder` | Error on the IdP side |
| `VERSION_MISMATCH` | `urn:oasis:names:tc:SAML:2.0:status:VersionMismatch` | Protocol version mismatch |

### Reading attributes

```php
$nameId       = $authnResponse->nameId?->value;   // NameID value, if present
$nameIdFormat = $authnResponse->nameId?->format;  // NameID format, if present
$sessionIndex = $authnResponse->sessionIndex;     // SessionIndex, if present — keep it for logout

// Get a specific attribute
$email = $authnResponse->getAttributeByName('email')?->values[0];

// Iterate over all attributes
foreach ($authnResponse->attributes as $attribute) {
    $name   = $attribute->name;
    $values = $attribute->values; // string[]
}
```

The `AuthnResponse` object properties:

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Response ID |
| `issuer` | `string` | The IdP's entity ID |
| `status` | `?Status` | Authentication result |
| `nameId` | `?NameId` | Subject NameID (`value` + `format`) — pass it directly to [`sendLogoutRequest()`](../single-logout/logout-request) later |
| `sessionIndex` | `?string` | Session index of the authenticated session — pass it to [`sendLogoutRequest()`](../single-logout/logout-request) later |
| `inResponseTo` | `?string` | ID of the original `AuthnRequest` |
| `attributes` | `Attribute[]` | User attributes |
| `relayState` | `?string` | RelayState forwarded from the request |

### What is checked

`handleAuthnResponse()` throws a `SamlException` when any check fails:

| Check | Rejected when |
|---|---|
| Signature | Neither the Response nor every assertion carries a valid signature from the `Validate` issuer. Responses where only the assertions are signed are accepted |
| Issuer | The Response or an assertion `Issuer` is not the `Validate` entity ID |
| Destination | The Response `Destination` is not your ACS URL |
| InResponseTo | The response does not answer the request given in `InResponseTo`, or answers no request without `AllowUnsolicited` |
| Subject confirmation | No bearer `SubjectConfirmationData` has your ACS URL as `Recipient` and a `NotOnOrAfter` in the future |
| Conditions | No `Conditions`, outside `NotBefore`/`NotOnOrAfter`, no `AudienceRestriction`, or no audience with your entity ID |
| Replay | A `ReplayStore` context is given and the assertion ID was already used |

```php
use Litesaml\Exceptions\SamlException;

try {
    $authnResponse = $spWrapper->handleAuthnResponse($request, new ContextList(
        new Validate($idp),
        new InResponseTo($session->get('saml_request_id')),
    ));
} catch (SamlException $e) {
    // Reject the login
}
```

Times are compared with a 120-second tolerance. Change it with `new ClockSkew($seconds)` (`Litesaml\Models\Messages\Context\ClockSkew`).

An unsuccessful response (for example `Status::REQUESTER`) without assertions is returned with its status, so you can show the IdP error. Always check `isSuccess()` before logging the user in.

### Rejecting replayed assertions

Pass a `ReplayStore` with any `LightSaml\Store\Id\IdStoreInterface` implementation. Use a store shared by all your servers, which keeps entries until the assertions expire (a cache or a database table):

```php
use Litesaml\Models\Messages\Context\ReplayStore;

$authnResponse = $spWrapper->handleAuthnResponse($request, new ContextList(
    new Validate($idp),
    new InResponseTo($session->get('saml_request_id')),
    new ReplayStore($idStore),
));
```

### Encrypted assertions

If the IdP sent encrypted attributes, configure the SP's `encryption` certificate with a `PrivateKey`. The wrapper decrypts them automatically — no extra code is needed. See [Decrypt assertion](../security/decrypt-assertion).
