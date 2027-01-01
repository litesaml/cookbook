---
sidebar_position: 6
title: Upgrading lightsaml to 6.x from 4.x
---

This guide is for projects that use the low-level [`litesaml/lightsaml`](https://github.com/litesaml/lightsaml) package directly. If you use `litesaml/saml`, follow [Upgrading to 7.0 from 6.x](./7.0-from-6.x.md) and the earlier guides instead. To leave the low-level API, see [Upgrade from lightsaml](./lightsaml.md).

lightsaml 4.x reaches its end of life on **June 30, 2027**, and 5.x on **December 31, 2027**. You can go from 4.x to 6.x directly.

:::note Coming from 5.x?
The API changes below were made in 5.0, so you already have them. Only read [step 1](#1-update-to-the-latest-4x-or-5x-first) and [step 2](#2-update-the-dependencies).

One more change: `LogoutRequest::getNameID()` returns `null` when the request has no `NameID`, so check its result before you use it.
:::

:::warning phpseclib 4
lightsaml 6.x requires phpseclib 3. If another package needs phpseclib 4 (for example `laravel/socialite ^5.31`), stay on lightsaml 5.1.x and follow [issue #124](https://github.com/litesaml/lightsaml/issues/124).
:::

## What changed

| Area | 4.x | 6.x |
|---|---|---|
| PHP | 8.3+ (4.9), 8.1+ before | 8.4+ |
| HTTP messages | `symfony/http-foundation` | PSR-7 and PSR-17 |
| Serialization contexts | `LightSaml\Model\Context\*` | `LightSaml\Context\Model\*` |
| Pimple containers | `LightSaml\Bridge\Pimple\*` | Removed |
| Session stores, `SystemTimeProvider`, `FixedTrustOptionsStore` | Included | Removed, write your own |
| Types | Mostly PHPDoc | Native parameter and return types |

## 1. Update to the latest 4.x or 5.x first

The latest 4.x and 5.x releases already contain the security checks of 6.x. Updating to them first separates two kinds of problems: messages from a partner that are now rejected, and code that must change.

```bash
composer require "litesaml/lightsaml:^4.9"   # or ^5.2.5
```

Then test a login and a logout with each of your partners. These messages are now rejected:

- assertions encrypted with RSA-1.5 key transport: ask the partner to use RSA-OAEP
- assertions whose `AudienceRestriction` does not include your entity ID
- assertions whose `Issuer` is not the issuer of the Response
- XML signatures that do not follow the SAML signature profile
- empty or invalid signatures in the query string

Assertions that you encrypt now use RSA-OAEP instead of RSA-1.5, so check that your partners can decrypt them.

## 2. Update the dependencies

lightsaml 6.x requires PHP 8.4. It depends on the PSR-7 and PSR-17 interfaces only, so you also need an implementation, such as `nyholm/psr7`:

```bash
composer require "litesaml/lightsaml:^6.3.1" nyholm/psr7
```

Do not use 6.3.0: its Packagist package is incorrect.

If your application uses Symfony or Laravel, also install the bridge that converts requests and responses:

```bash
composer require symfony/psr-http-message-bridge
```

## 3. Rename the serialization contexts

`SerializationContext` and `DeserializationContext` moved to another namespace. Their API is the same.

**Before**

```php
use LightSaml\Model\Context\DeserializationContext;
use LightSaml\Model\Context\SerializationContext;
```

**After**

```php
use LightSaml\Context\Model\DeserializationContext;
use LightSaml\Context\Model\SerializationContext;
```

## 4. Use PSR-7 with the bindings

`getBindingByRequest()` and `receive()` take a `Psr\Http\Message\ServerRequestInterface`, and `send()` returns a `Psr\Http\Message\ResponseInterface`.

### Receive a message

**Before**

```php
use LightSaml\Binding\BindingFactory;
use LightSaml\Context\Profile\MessageContext;
use Symfony\Component\HttpFoundation\Request;

$request = Request::createFromGlobals();

$binding = (new BindingFactory())->getBindingByRequest($request);
$context = new MessageContext();
$binding->receive($request, $context);
```

**After**

```php
use LightSaml\Binding\BindingFactory;
use LightSaml\Context\Profile\MessageContext;
use Nyholm\Psr7\Factory\Psr17Factory;
use Symfony\Bridge\PsrHttpMessage\Factory\PsrHttpFactory;

$psr17 = new Psr17Factory();
$psrRequest = (new PsrHttpFactory($psr17, $psr17, $psr17, $psr17))->createRequest($request);

$binding = (new BindingFactory())->getBindingByRequest($psrRequest);
$context = new MessageContext();
$binding->receive($psrRequest, $context);
```

If your framework already gives you a PSR-7 request, pass it directly.

### Send a message

`send()` needs PSR-17 factories to create the response. Without them, it throws a `LightSamlMissingFactoryException`.

**Before**

```php
$binding = (new BindingFactory())->create(SamlConstants::BINDING_SAML2_HTTP_POST);

return $binding->send($context);
```

**After**

```php
use Symfony\Bridge\PsrHttpMessage\Factory\HttpFoundationFactory;

$psr17 = new Psr17Factory();
$bindingFactory = new BindingFactory(responseFactory: $psr17, streamFactory: $psr17);
$binding = $bindingFactory->create(SamlConstants::BINDING_SAML2_HTTP_POST);

$psrResponse = $binding->send($context);

// Symfony or Laravel only: convert the response back
return (new HttpFoundationFactory())->createResponse($psrResponse);
```

`SamlPostResponse` no longer extends the Symfony `Response`, and its `renderContent()` method is removed: the HTML form is already in the body of the response.

## 5. Replace the removed classes

### Session stores

`RequestStateSessionStore` and `SsoStateSessionStore` depended on the Symfony session. If you used them, add these classes to your project:

```php
namespace App\Saml;

use LightSaml\Store\Request\AbstractRequestStateArrayStore;
use Symfony\Component\HttpFoundation\Session\SessionInterface;

class RequestStateSessionStore extends AbstractRequestStateArrayStore
{
    public function __construct(
        private readonly SessionInterface $session,
        private readonly string $providerId,
        private readonly string $prefix = 'saml_request_state_',
    ) {
    }

    protected function getArray(): array
    {
        return $this->session->get($this->getKey(), []);
    }

    protected function setArray(array $arr): void
    {
        $this->session->set($this->getKey(), $arr);
    }

    private function getKey(): string
    {
        return sprintf('%s_%s', $this->providerId, $this->prefix);
    }
}
```

```php
namespace App\Saml;

use LightSaml\State\Sso\SsoState;
use LightSaml\Store\Sso\SsoStateStoreInterface;
use Symfony\Component\HttpFoundation\Session\SessionInterface;

class SsoStateSessionStore implements SsoStateStoreInterface
{
    public function __construct(
        private readonly SessionInterface $session,
        private readonly string $key,
    ) {
    }

    public function get(): SsoState
    {
        $state = $this->session->get($this->key);
        if (!$state instanceof SsoState) {
            $state = new SsoState();
            $this->set($state);
        }

        return $state;
    }

    public function set(SsoState $ssoState): void
    {
        $ssoState->setLocalSessionId($this->session->getId());
        $this->session->set($this->key, $ssoState);
    }
}
```

They use the same session keys as in 4.x. Clear the existing sessions when you deploy: 6.x cannot read an `SsoState` that 4.x stored with a missing value, such as an empty `SessionIndex`.

### Time provider

```php
namespace App\Saml;

use DateTime;
use LightSaml\Provider\TimeProvider\TimeProviderInterface;

class SystemTimeProvider implements TimeProviderInterface
{
    public function getTimestamp(): int
    {
        return time();
    }

    public function getDateTime(): DateTime
    {
        return new DateTime();
    }
}
```

### Trust options

`FixedTrustOptionsStore` returned the same options for every entity ID:

```php
namespace App\Saml;

use LightSaml\Meta\TrustOptions\TrustOptions;
use LightSaml\Store\TrustOptions\TrustOptionsStoreInterface;

class FixedTrustOptionsStore implements TrustOptionsStoreInterface
{
    public function __construct(private readonly ?TrustOptions $options = null)
    {
    }

    public function get(string $entityId): ?TrustOptions
    {
        return $this->options;
    }

    public function has(string $entityId): bool
    {
        return true;
    }
}
```

To set options per entity ID, use `StaticTrustOptionsStore`, which is still included.

### Pimple containers

Everything under `LightSaml\Bridge\Pimple` is removed. Implement the interfaces of `LightSaml\Build\Container` with your own container. Two of them changed:

| Interface | Removed | Added |
|---|---|---|
| `SystemContainerInterface` | `getSession()` | `getResponseFactory()`, `getStreamFactory()` |
| `ServiceContainerInterface` | `getLogoutSessionResolver()` | - |

`SystemContainerInterface::getRequest()` now returns a PSR-7 `ServerRequestInterface`.

### Other removed methods

- `Helper::validateRequiredString()` and `Helper::validateOptionalString()`
- `serialize()` and `unserialize()` on `RequestState`, `SsoState`, `SsoSessionState` and `ParameterBag`: call PHP's `serialize($state)` and `unserialize($data)` instead

## 6. Add types to your own classes

lightsaml interfaces and classes now have native types. If you implement or extend them, your methods need compatible signatures, otherwise PHP stops with a fatal error.

**Before**

```php
class DatabaseIdStore implements IdStoreInterface
{
    public function set($entityId, $id, DateTime $expiryTime)
    {
        // ...
    }

    public function has($entityId, $id)
    {
        // ...
    }
}
```

**After**

```php
class DatabaseIdStore implements IdStoreInterface
{
    public function set(string $entityId, string $id, DateTime $expiryTime): void
    {
        // ...
    }

    public function has(string $entityId, string $id): bool
    {
        // ...
    }
}
```

The same applies to your entity descriptor and credential stores, attribute and name ID providers, and actions.

## 7. Check the getters of missing values

Some getters returned `null` when the value was missing. They now have a non-nullable return type and throw a `TypeError` or an `Error`. The most common ones are:

| Getter | When it throws |
|---|---|
| `getValidUntilTimestamp()` on `EntitiesDescriptor`, `IdpSsoDescriptor` and `SpSsoDescriptor` | The metadata has no `validUntil`. Call `getValidUntilDateTime()`, which returns `null` |
| `EntityDescriptor::getEntityID()` | The entity ID is not set |
| `Attribute::getName()` | The name is not set |
| `StatusCode::getValue()` | The value is not set |
| `Organization` and `ContactPerson` getters | The matching element is missing |

:::warning Known issue in 6.3.1 and earlier
`SessionProcessor` throws a `TypeError` when the assertion has no `SessionIndex`, or when its `NameID` has no `Format`. Both are optional in SAML. If you use `SessionProcessor`, test a login with each of your identity providers.
:::

Static analysis with [PHPStan](https://phpstan.org) finds most of the type errors of steps 3 to 6 before you run the code.
