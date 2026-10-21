These pages describe SDK **1.1**. For 1.0.x, see this wiki's history.

The OWA SDK for PHP adds [Open Web Analytics](https://github.com/Open-Web-Analytics/Open-Web-Analytics) tracking to a PHP application and calls OWA's REST API.

## Requirements

| | Version |
|---|---|
| OWA Server | **1.14** or later |
| PHP | **8.2** or later, with ext-json and ext-iconv |

ext-curl is used when it is installed. Without it the SDK uses PHP streams, which need `allow_url_fopen`. There are no other dependencies.

SDK 1.0.x works with older OWA servers. For upgrading from it, see [Upgrading from 1.0.x](#upgrading-from-10x).

## Installation

```
composer require open-web-analytics/owa-php-sdk
```

Without Composer, download a [release](https://github.com/Open-Web-Analytics/owa-php-sdk/releases) and load the SDK's own autoloader:

```php
require_once 'owa-php-sdk/owa-autoloader.php';
```

## Creating clients

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/owa/',   // where OWA Server is installed
] );

$tracker = $sdk->createTracker();
$sites   = $sdk->createSites();
```

Config passed to `new OwaSdk\sdk()` applies to every client. Config passed to `createTracker()` or `createSites()` applies to that client only and overrides it.

| Key | Default | |
|---|---|---|
| `instance_url` | | URL of the OWA Server install |
| `credentials` | | `api_key` and `auth_key`, see [Credentials](#credentials) |
| `timeout` / `connect_timeout` | `5` / `2` | seconds |
| `transport` | curl or streams | an `OwaSdk\Http\Transport`, to supply your own HTTP client |
| `debug` / `debug_log` | `false` / PHP's error log | debug messages and the file they go to |

The tracker has more settings; see [[Tracker]].

## Credentials

The [[Tracker]] needs no credentials. The REST clients, such as [[Sites]], need two:

1. **API key**: the OWA user's API key, shown on their profile page in OWA.
1. **Auth key**: the install's secret `OWA_AUTH_KEY`, from its `owa-config.php`.

The SDK looks for them in this order:

1. The `credentials` config array
1. The `OWA_API_KEY` and `OWA_AUTH_KEY` environment variables
1. PHP constants of the same names
1. A local credentials file

### Passing credentials in config

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/owa/',
    'credentials'  => [
        'api_key'  => 'YOUR_OWA_API_KEY',
        'auth_key' => 'YOUR_SECRET_OWA_AUTH_KEY',
    ],
] );
```

### Environment variables

Set `OWA_API_KEY` and `OWA_AUTH_KEY` for the user that runs the PHP process. The SDK reads them with `getenv()`. Under PHP-FPM, set them in the pool configuration (`env[OWA_API_KEY] = ...`).

### PHP constants

```php
define( 'OWA_API_KEY', 'your-api-key' );
define( 'OWA_AUTH_KEY', 'your-secret-auth-key' );
```

### Credentials file

An INI file at `~/.owa/credentials`, in the home directory of the user that runs the PHP process:

```ini
[defaults]
api_key = YOUR_OWA_API_KEY
auth_key = YOUR_SECRET_OWA_AUTH_KEY
```

The section may also be named `[default]`, or left out.

### How requests are signed

Every REST request carries the API key in `X-API-KEY` and a signature in `X-SIGNATURE`. The signature covers the full request URL, so **`instance_url` must use the scheme, host and port that OWA Server itself sees**. Behind a proxy that rewrites the host or terminates TLS, use the URL OWA is configured with (`OWA_PUBLIC_URL`).

## Errors

The SDK does not throw on a failed request. Tracking methods return `false`, and REST methods return `null`. `getLastErrors()` lists the reasons, and `getLastResponse()` holds the HTTP response:

```php
if ( $sites->listSites() === null ) {
    print_r( $sites->getLastErrors() );   // e.g. [ 'HTTP 401' ] or the API's validation messages
}
```

A failure is also written to PHP's error log, by method and path only, without credentials or visitor data.

## Upgrading from 1.0.x

| | 1.0.x | 1.1 |
|---|---|---|
| PHP | 7.2.5+ | 8.2+ |
| OWA Server | any 1.x | 1.14+ |
| HTTP client | Guzzle | built in; `getHttpClient()` returns an `OwaSdk\Http\Transport` |
| Tracking methods return | a Guzzle response, or `null` | `bool` |
| A failed REST request | Guzzle exception details in the error log, credentials included | `null`, with reasons in `getLastErrors()` |
| Session cookie | `owa_s` | `owa_s_<siteId>`, migrated on the visitor's next request |
| Billing address on `addTransaction()` | sent under names OWA 1.14 discards | stored |
| Do Not Track | ignored | respected; see [Do Not Track](Tracker#do-not-track) |
| `debug` | also turned on `display_errors` | only writes debug messages |

`addOrganicSearchEngine()` now does nothing; OWA Server classifies referrers itself.

## Clients

- [[Tracker]]
- [[Sites]]
