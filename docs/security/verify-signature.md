---
title: Verify signature
sidebar_position: 3
---

Signatures are verified inline, at the point of receiving a message. There is no way to verify a signature after the fact on an already-parsed message.

## Automatic verification on receive

All `handle*` methods accept a `ContextList`. Pass a `Validate` context built with the expected sender's descriptor, and the method verifies the signature and throws a `SamlException` if it is missing or invalid.

Since 6.0, `Validate` is **required** to handle an `AuthnResponse`, a `LogoutRequest` or a `LogoutResponse`: without it, these methods throw. It stays optional for `handleAuthnRequest()`. Besides the signature, `Validate` also checks the message issuer, destination and, for an `AuthnResponse`, the assertions themselves (see [Authentication response](../authentication/authn-response#what-is-checked)).

An `AuthnResponse` is accepted when either the Response is signed, or every assertion it contains is signed, including encrypted assertions once decrypted.

```php
use Litesaml\Exceptions\SamlException;
use Litesaml\Models\Messages\Context\ContextList;
use Litesaml\Models\Messages\Context\InResponseTo;
use Litesaml\Models\Messages\Context\Validate;

try {
    $authnResponse = $spWrapper->handleAuthnResponse(
        $request,
        new ContextList(
            new Validate($idp), // Must have $idp->signing configured with the IdP's public certificate
            new InResponseTo($session->get('saml_request_id')), // The RequestId of your AuthnRequest
        ),
    );
} catch (SamlException $e) {
    // Signature validation failed
}
```

This pattern works for all handle methods on both wrappers:

```php
$spWrapper->handleAuthnResponse($request, new ContextList(new Validate($idp), new InResponseTo($session->get('saml_request_id'))));
$spWrapper->handleLogoutRequest($request, new ContextList(new Validate($idp)));
$spWrapper->handleLogoutResponse($request, new ContextList(new Validate($idp)));

$idpWrapper->handleAuthnRequest($request, new ContextList(new Validate($sp)));
$idpWrapper->handleLogoutRequest($request, new ContextList(new Validate($sp)));
$idpWrapper->handleLogoutResponse($request, new ContextList(new Validate($sp)));
```

## Requirement

The issuer descriptor must have its `signing` property set to a `Certificate` with at least a `PublicKey`:

```php
use Litesaml\Models\Descriptors\Certificate;
use Litesaml\Models\Descriptors\Idp;
use Litesaml\Models\Descriptors\PublicKey;

$idp = new Idp(
    ...,
    signing: new Certificate(
        publicKey: new PublicKey(file_get_contents('/path/to/idp-cert.pem')),
        // No PrivateKey needed — only the public key is required for verification
    ),
);
```

## Several signing certificates

While it renews its certificate, a partner publishes the old and the new one. Since 6.2, [`MetadataParser::parse()`](../metadata/parse.md) keeps them all, and a message signed with any of them is accepted.

If you build the descriptor yourself, list the other certificates in `additionalSigning`:

```php
$idp = new Idp(
    ...,
    signing: new Certificate(new PublicKey(file_get_contents('/path/to/idp-cert.pem'))),
    additionalSigning: [
        new Certificate(new PublicKey(file_get_contents('/path/to/idp-new-cert.pem'))),
    ],
);
```

Remove a certificate as soon as the partner no longer uses it: every certificate listed is trusted.

## Mandatory validation in 6.0

litesaml/saml `6.0` makes `Validate` mandatory for responses and logout messages, and checks the audience, destination, validity times, `InResponseTo` and replays of authentication responses. See [Upgrading to 6.0 from 5.x](../getting-started/upgrade-guide/6.0-from-5.x).

## Validation hardening in 5.0

litesaml/saml `5.0` moves to xmlseclibs 4, which tightens signature verification. These checks are transparent for compliant SAML, but a non-compliant sender that passed `Validate` before may now be rejected: signed documents carrying a `DOCTYPE` are refused, XPath-filter transforms in the signature are refused, and the `SignatureMethod` is bound to the key type so an algorithm-substitution attempt no longer verifies. See [Upgrading to 5.0 from 4.x](../getting-started/upgrade-guide/5.0-from-4.x).
