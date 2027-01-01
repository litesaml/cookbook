---
sidebar_position: 1
title: Overview
---

Single Logout (SLO) allows either the SP or the IdP to terminate all active sessions across the federation. The flow consists of a logout request followed by a logout response.

Either party can initiate the logout. The other party receives the request, terminates its session, and replies with a response.

## When a party does not support SLO

Since 6.1, the `slo` endpoint of an `Idp` or an `Sp` is optional. Without it, the logout methods throw a `SamlException`:

- `sendLogoutRequest()` and `sendLogoutResponse()`, when the **recipient** has no `slo`
- `handleLogoutRequest()` and `handleLogoutResponse()`, when **your own** descriptor has no `slo`

Check the recipient before starting a logout, and only end the local session if it has no SLO endpoint:

```php
use Litesaml\Models\Messages\Context\ContextList;

// End the local session first, then:
if ($idp->slo !== null) {
    $response = $spWrapper->sendLogoutRequest($idp, new ContextList($nameId));
}
```

Without SLO, the user stays logged in on the other side.

## Pages

- [Logout request](./logout-request.md) — send or receive a `LogoutRequest`
- [Logout response](./logout-response.md) — send or receive a `LogoutResponse`
