---
sidebar_position: 3
title: Logout response
---

A `LogoutResponse` is sent in reply to a `LogoutRequest`. It confirms that the session has been terminated.

## Send a logout response

After receiving and processing a `LogoutRequest`, send a response back to the initiator using `sendLogoutResponse()`:

```php
// $recipient: the party that sent the LogoutRequest (their SLO endpoint is used)
$response = $spWrapper->sendLogoutResponse($idp);
// or
$response = $idpWrapper->sendLogoutResponse($sp);
```

The response always carries a `Success` status. It is signed if the sender has a signing certificate configured.

Pass the ID of the request you answer, so the initiator can match the response:

```php
use Litesaml\Models\Messages\Context\ContextList;
use Litesaml\Models\Messages\Context\InResponseTo;

$response = $spWrapper->sendLogoutResponse($idp, new ContextList(
    new InResponseTo($logoutRequest->id),
));
```

## Receive a logout response

At your SLO endpoint (when you initiated the logout), call `handleLogoutResponse()` with a `Validate` context, required since 6.0, and the ID of the `LogoutRequest` you sent:

```php
use Litesaml\Models\Messages\Context\InResponseTo;

$logoutResponse = $spWrapper->handleLogoutResponse($request, new ContextList(
    new Validate($idp),
    new InResponseTo($session->get('saml_logout_request_id')),
));
// or
$logoutResponse = $idpWrapper->handleLogoutResponse($request, new ContextList(new Validate($sp)));

$id         = $logoutResponse->id;
$relayState = $logoutResponse->relayState;
```

The returned `LogoutResponse` object:

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique response ID |
| `issuer` | `string` | Entity ID of the sender |
| `relayState` | `?string` | Opaque state string forwarded from the request |

### Validation

The signature is mandatory. The response `Issuer` must be the `Validate` entity ID, its `Destination` your SLO URL, and its `InResponseTo` the given request ID.

```php
use Litesaml\Exceptions\SamlException;
use Litesaml\Models\Messages\Context\ContextList;
use Litesaml\Models\Messages\Context\Validate;

try {
    $logoutResponse = $spWrapper->handleLogoutResponse($request, new ContextList(
        new Validate($idp),
    ));
} catch (SamlException $e) {
    // Signature is missing or invalid
}
```

## Typical SLO flow

```
SP                        IdP
 |                          |
 |--- LogoutRequest ------->|  (SP initiates)
 |                          |  (IdP terminates session)
 |<-- LogoutResponse -------|
 |                          |
```

```php
use Litesaml\Models\Messages\Context\ContextList;
use Litesaml\Models\Messages\Context\InResponseTo;
use Litesaml\Models\Messages\Context\Validate;

// Route: POST /saml/slo (SP side — receiving response after SP initiated)
$logoutResponse = $spWrapper->handleLogoutResponse($request, new ContextList(new Validate($idp)));
// Redirect to the logged-out page

// Route: GET /saml/slo (SP side — receiving a request initiated by IdP)
$logoutRequest = $spWrapper->handleLogoutRequest($request, new ContextList(new Validate($idp)));
// Terminate session
$response = $spWrapper->sendLogoutResponse($idp, new ContextList(new InResponseTo($logoutRequest->id)));
// Emit $response
```
