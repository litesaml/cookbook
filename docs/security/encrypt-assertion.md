---
title: Encrypt assertion
sidebar_position: 4
---

The IdP can encrypt the assertion so that only the intended SP can read it. Mark an `Attribute` as `encrypted: true` when calling `sendAuthnResponse()`: since 6.0, the whole assertion, with all its attributes and the subject, is then encrypted.

## IdP: send encrypted attributes

```php
use Litesaml\Models\Messages\Context\Attribute;
use Litesaml\Models\Messages\Context\ContextList;

$response = $idpWrapper->sendAuthnResponse($sp, new ContextList(
    new Attribute('email',       ['user@example.com']),               // Encrypted too: in the same assertion
    new Attribute('ssn',         ['123-45-6789'], encrypted: true),   // Encrypted
    new Attribute('accessToken', ['tok_abc123'],  encrypted: true),   // Encrypted
));
```

The response contains a single `EncryptedAssertion` element. Up to 5.x, plaintext and encrypted attributes were split into two assertions. The IdP encrypts the assertion body with AES-128-CBC and wraps the session key with the SP's public encryption key using RSA-OAEP (`http://www.w3.org/2001/04/xmlenc#rsa-oaep-mgf1p`).

Since litesaml/saml `5.0` the key transport algorithm is RSA-OAEP. Earlier versions used RSA-1.5, which the decrypting side now refuses by default — see [Upgrading to 5.0 from 4.x](../getting-started/upgrade-guide/5.0-from-4.x).

## Requirement: SP encryption certificate

For the IdP to encrypt attributes, the target `Sp` descriptor must have an `encryption` certificate configured with a `PublicKey`:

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
    encryption: new Certificate(
        publicKey: new PublicKey(file_get_contents('/path/to/sp-enc-cert.pem')),
        // No PrivateKey needed on the IdP side — only the SP's public key is used to encrypt
    ),
);
```

If `$sp->encryption` is `null` and the response includes encrypted attributes, `sendAuthnResponse()` throws a `SamlException`.

## Publishing the encryption certificate

The SP's encryption certificate must be published in its metadata so the IdP can retrieve it. `ServiceProviderWrapper::generateMetadata()` includes the `encryption` certificate automatically under a `<KeyDescriptor use="encryption">` element — see [Generate metadata](../metadata/generate).

## Decryption on the SP side

The SP decrypts the assertion automatically in `handleAuthnResponse()` when `$sp->encryption` includes a `PrivateKey`. See [Decrypt assertion](decrypt-assertion).
