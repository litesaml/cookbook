---
sidebar_position: 3
title: Identity Provider
---

An Identity Provider (IdP) authenticates users on behalf of Service Providers. This page shows how to configure an `IdentityProviderWrapper` and use it to respond to authentication requests.

## 1. Configure your IdP descriptor

The `Idp` class describes your IdP: its entity ID, its Single Sign-On (SSO) endpoint, and optionally its Single Logout (SLO) endpoint and its signing certificate.

```php
use Litesaml\Models\Descriptors\Certificate;
use Litesaml\Models\Descriptors\Endpoint;
use Litesaml\Models\Descriptors\Idp;
use Litesaml\Models\Descriptors\PrivateKey;
use Litesaml\Models\Descriptors\PublicKey;
use Litesaml\Enums\BindingType;

$idp = new Idp(
    entityId: 'https://my-idp.example.com',
    sso: new Endpoint('https://my-idp.example.com/saml/sso', BindingType::REDIRECT),
    slo: new Endpoint('https://my-idp.example.com/saml/slo', BindingType::REDIRECT),
    signing: new Certificate(
        publicKey: new PublicKey(file_get_contents('/path/to/idp-cert.pem')),
        privateKey: new PrivateKey(file_get_contents('/path/to/idp-key.pem')),
    ),
);
```

When a `signing` certificate with a `PrivateKey` is provided, all outgoing responses are signed automatically.

Since 6.1, `slo` is optional: leave it out if your IdP does not support [Single Logout](../single-logout/index.md).

## 2. Configure the SP descriptor

You need an `Sp` descriptor for each Service Provider you trust. Build it from their metadata or manually, without `slo` if the SP does not support Single Logout.

```php
use Litesaml\Models\Descriptors\Certificate;
use Litesaml\Models\Descriptors\Endpoint;
use Litesaml\Models\Descriptors\PublicKey;
use Litesaml\Models\Descriptors\Sp;
use Litesaml\Enums\BindingType;

$sp = new Sp(
    entityId: 'https://my-app.example.com',
    acs: new Endpoint('https://my-app.example.com/saml/acs', BindingType::POST),
    slo: new Endpoint('https://my-app.example.com/saml/slo', BindingType::REDIRECT),
    signing: new Certificate(
        publicKey: new PublicKey(file_get_contents('/path/to/sp-cert.pem')),
    ),
);
```

## 3. Instantiate the wrapper

```php
use Nyholm\Psr7\Factory\Psr17Factory;
use Litesaml\IdentityProviderWrapper;
use Litesaml\Support\MessageHandler;

$factory = new Psr17Factory();
$handler = new MessageHandler($factory, $factory);

$idpWrapper = new IdentityProviderWrapper($idp, $handler);
```

## 4. Handle an authentication request

When a Service Provider sends an `AuthnRequest` to your SSO endpoint, call `handleAuthnRequest()`:

```php
// $request is the PSR-7 ServerRequestInterface at your SSO endpoint
$authnRequest = $idpWrapper->handleAuthnRequest($request);

$spEntityId  = $authnRequest->issuer;
$requestId   = $authnRequest->id;   // Pass it as InResponseTo when you answer
$relayState  = $authnRequest->relayState;
```

To validate the SP's signature on the request:

```php
use Litesaml\Models\Messages\Context\ContextList;
use Litesaml\Models\Messages\Context\Validate;

$authnRequest = $idpWrapper->handleAuthnRequest($request, new ContextList(
    new Validate($sp),
));
```

## 5. Send an authentication response

After authenticating the user, call `sendAuthnResponse()` with the SP descriptor and the user's attributes:

```php
use Litesaml\Models\Messages\Context\Attribute;
use Litesaml\Models\Messages\Context\ContextList;

use Litesaml\Models\Messages\Context\InResponseTo;

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new InResponseTo($authnRequest->id),
    new Attribute('email',       ['user@example.com']),
    new Attribute('displayName', ['Jane Doe']),
    new Attribute('role',        ['admin', 'editor']),
));

// Emit the PSR-7 response — it auto-submits a POST form to the SP's ACS
```

The assertion is bound to this SP (`AudienceRestriction`, `Recipient`) and valid for 300 seconds. See [Authentication response](../authentication/authn-response#what-the-assertion-contains).

The response is always sent to the SP's ACS endpoint using the HTTP-POST binding. The IdP's assertion is signed automatically if `$idp->signing` is configured with a `PrivateKey`.

To set the assertion's `NameID`, add a `NameId` context:

```php
use Litesaml\Models\Messages\Context\NameId;

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new NameId('user@example.com', 'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress'),
    new Attribute('displayName', ['Jane Doe']),
));
```

To send encrypted attributes instead, see [Encrypt assertion](../security/encrypt-assertion).
