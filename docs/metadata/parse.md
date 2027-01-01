---
sidebar_position: 3
title: Parse metadata
---

`MetadataParser::parse()` parses any SAML metadata XML and returns an `Entity` (either `Idp` or `Sp`) or an `EntityList` when the document is a federation `EntitiesDescriptor`.

```php
use Litesaml\Support\MetadataParser;

$xml = file_get_contents('https://idp.example.com/saml/metadata');
$result = MetadataParser::parse($xml);
```

## Single entity

When the XML contains a single `<EntityDescriptor>`, `parse()` returns an `Idp` or `Sp` depending on the descriptor type found inside.

```php
use Litesaml\Models\Descriptors\Idp;
use Litesaml\Models\Descriptors\Sp;
use Litesaml\Support\MetadataParser;

$entity = MetadataParser::parse($xml);

if ($entity instanceof Idp) {
    // Use as IdP descriptor
    $spWrapper->sendAuthnRequest($entity);
}

if ($entity instanceof Sp) {
    // Use as SP descriptor
    $idpWrapper->sendAuthnResponse($entity, $attributes);
}
```

### What is extracted

**For an IdP entity:**

| `Idp` property | Source in XML |
|---|---|
| `entityId` | `<EntityDescriptor entityID="...">` |
| `sso` | First `<SingleSignOnService>` in `<IDPSSODescriptor>` |
| `slo` | First `<SingleLogoutService>` with a Redirect or POST binding in `<IDPSSODescriptor>`, or `null` |
| `signing` | First `<KeyDescriptor use="signing">` certificate |
| `additionalSigning` | The other signing certificates |
| `nameIdFormats` | All `<NameIDFormat>` elements in `<IDPSSODescriptor>` |
| `validUntil` | Earliest `validUntil` that applies to the entity, or `null` |
| `cacheDuration` | Shortest `cacheDuration` that applies to the entity, or `null` |

**For an SP entity:**

| `Sp` property | Source in XML |
|---|---|
| `entityId` | `<EntityDescriptor entityID="...">` |
| `acs` | First `<AssertionConsumerService>` in `<SPSSODescriptor>` |
| `slo` | First `<SingleLogoutService>` with a Redirect or POST binding in `<SPSSODescriptor>`, or `null` |
| `signing` | First `<KeyDescriptor use="signing">` certificate |
| `additionalSigning` | The other signing certificates |
| `encryption` | First `<KeyDescriptor use="encryption">` certificate |
| `nameIdFormats` | All `<NameIDFormat>` elements in `<SPSSODescriptor>` |
| `validUntil` | Earliest `validUntil` that applies to the entity, or `null` |
| `cacheDuration` | Shortest `cacheDuration` that applies to the entity, or `null` |

Since 6.1, metadata without a `<SingleLogoutService>` is accepted, and logout endpoints with another binding, such as SOAP, are skipped. Check that `slo` is not `null` before starting a logout.

Since 6.2, a `<KeyDescriptor>` without a `use` attribute applies to both signing and encryption. Certificates with an explicit `use` come first. All the signing certificates are tried when [verifying a signature](../security/verify-signature.md#several-signing-certificates).

## Verify the metadata signature

Metadata tells you which certificates to trust, so whoever can modify it can impersonate the IdP. When you download it, pass the certificate it must be signed with (since 6.2):

```php
use Litesaml\Models\Descriptors\Certificate;
use Litesaml\Models\Descriptors\PublicKey;
use Litesaml\Support\MetadataParser;

$entity = MetadataParser::parse(
    $xml,
    trustedCertificate: new Certificate(new PublicKey(file_get_contents('/path/to/metadata-cert.pem'))),
);
```

Get this certificate from your partner or federation through another trusted channel, never from the metadata itself.

`parse()` throws a `SamlException` when the metadata is not signed, was modified, or is signed with another key. The whole document must be signed: in a federation, a signature on a single entity is not enough. Without `trustedCertificate`, signatures are not checked.

## Reject expired metadata

Metadata can declare an expiry date with `validUntil`. By default, `parse()` accepts expired metadata, and you can read the date on the entity. Since 6.2, `rejectExpired` refuses it:

```php
$entity = MetadataParser::parse($xml, rejectExpired: true);
```

- Expired metadata throws a `SamlException`, with a 120-second tolerance.
- In a federation that is still valid, expired entities are left out of the `EntityList`.
- Metadata without a `validUntil` never expires.

This is only checked when parsing: if you cache the parsed entity, see [Caching](#caching).

## Federation metadata (EntitiesDescriptor)

When the XML root is `<EntitiesDescriptor>` (a federation metadata document), `parse()` returns an `EntityList`:

```php
use Litesaml\Models\Descriptors\EntityList;
use Litesaml\Models\Descriptors\Idp;
use Litesaml\Support\MetadataParser;

$result = MetadataParser::parse($federationXml);

if ($result instanceof EntityList) {
    foreach ($result->entities as $entity) {
        if ($entity instanceof Idp) {
            // Register this IdP
        }
    }
}
```

`EntityList::$entities` is an `Entity[]` array that can contain a mix of `Idp` and `Sp` objects.

## Error handling

`MetadataParser::parse()` throws a `SamlException` when:

- An `<EntityDescriptor>` contains neither an `<IDPSSODescriptor>` nor an `<SPSSODescriptor>`
- The SSO endpoint of an IdP, or the ACS endpoint of an SP, is missing, has no location or binding, or uses an unsupported binding
- A `<SingleLogoutService>` has no location or binding
- `trustedCertificate` is given, and the metadata has no valid signature from it
- `rejectExpired` is `true`, and the metadata has expired

```php
use Litesaml\Exceptions\SamlException;
use Litesaml\Support\MetadataParser;

try {
    $entity = MetadataParser::parse($xml);
} catch (SamlException $e) {
    // Invalid or incomplete metadata
}
```

## Caching

Metadata documents change rarely. Cache the parsed result or the raw XML and re-parse only when needed.

Since 6.2, `cacheDuration` (a `DateInterval`) and `validUntil` (a `DateTimeImmutable`) tell you how long you can keep an entity:

```php
$expiresAt = (new DateTimeImmutable())->add($idp->cacheDuration ?? new DateInterval('P1D'));

if ($idp->validUntil !== null) {
    $expiresAt = min($expiresAt, $idp->validUntil);
}
```

Download the metadata again regularly, so that you get your partner's new certificate before it is used.
