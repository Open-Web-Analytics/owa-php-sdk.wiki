These pages describe SDK **2.0**, for OWA Server 2.0 and later.

The OWA SDK for PHP adds [Open Web Analytics](https://github.com/Open-Web-Analytics/Open-Web-Analytics) tracking to a PHP application and calls OWA's REST API.

## Requirements

| | Version |
|---|---|
| OWA Server | **2.0** or later |
| PHP | **8.2** or later, with ext-json and ext-iconv |

ext-curl is used when it is installed. Without it the SDK uses PHP streams, which need `allow_url_fopen`. There are no other dependencies.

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
    'instance_url' => 'https://owa.example.com/',   // where OWA Server is installed
] );

$tracker  = $sdk->createTracker();
$profiles = $sdk->createProfiles();
$users    = $sdk->createUsers();
$reports  = $sdk->createReports();
```

Config passed to `new OwaSdk\sdk()` applies to every client. Config passed to a `create...()` method applies to that client only and overrides it.

| Key | Default | |
|---|---|---|
| `instance_url` | | URL of the OWA Server install |
| `credentials` | | `[ 'app_password' => '...' ]`, see [Application passwords](#application-passwords) |
| `timeout` / `connect_timeout` | `5` / `2` | seconds |
| `transport` | curl or streams | an `OwaSdk\Http\Transport`, to supply your own HTTP client |
| `allow_insecure_app_password` | `false` | send an application password to an `http://` `instance_url` |
| `debug` / `debug_log` | `false` / PHP's error log | debug messages and the file they go to |

The [[tracker|Tracker]] has more settings.

## Clients

| Client | | Credentials |
|---|---|---|
| [[Tracker\|Tracker]] | Tracks page views, custom events, site searches, purchases and refunds | none |
| [[Profiles\|Profiles]] | Lists and adds Observation Profiles, and gives users access to them | application password |
| [[Users\|Users]] | Lists, adds and deletes users | application password |
| [[Reports\|Reports]] | Runs report queries | application password |

## Application passwords

The REST clients sign in with an application password: a named, revocable credential for one OWA user, which acts with that user's role and access to Properties. Create one in OWA under **Settings → My preferences → Application passwords**, or with the `app-password-create` CLI command. It is 44 characters and shown once. See [Application Passwords](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Application-Passwords) in the OWA Server wiki.

The SDK looks for it in this order:

1. `app_password` in the `credentials` config array
1. The `OWA_APP_PASSWORD` environment variable
1. A PHP constant of the same name
1. `app_password` in the file `~/.owa/credentials`

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/',
    'credentials'  => [ 'app_password' => 'YOUR_OWA_APP_PASSWORD' ],
] );
```

The environment variable is read with `getenv()`. Under PHP-FPM, set it in the pool configuration (`env[OWA_APP_PASSWORD] = ...`).

```php
define( 'OWA_APP_PASSWORD', 'YOUR_OWA_APP_PASSWORD' );
```

The credentials file is an INI file in the home directory of the user that runs the PHP process:

```ini
[defaults]
app_password = YOUR_OWA_APP_PASSWORD
```

The section may also be named `[default]`, or left out.

The SDK sends the password as `Authorization: Bearer <password>`. Without one, a REST request is not sent and `getLastErrors()` returns `[ 'No application password: set credentials[app_password], OWA_APP_PASSWORD or ~/.owa/credentials' ]`.

### HTTPS

The SDK does not send an application password to an `http://` `instance_url`. The request fails without being sent, and `getLastErrors()` returns `[ 'Application password not sent: instance_url is not https' ]`. OWA Server refuses one over plain HTTP too, unless its **Application Passwords Need HTTPS** setting is off. For such an install:

```php
$profiles = $sdk->createProfiles( [ 'allow_insecure_app_password' => true ] );
```

Behind a proxy that terminates TLS, the proxy must send `X-Forwarded-Proto: https` or `X-Forwarded-Port: 443` for OWA Server to count the request as HTTPS. Apache withholds the `Authorization` header from PHP-FPM unless it sets `CGIPassAuth On`, or OWA's own `.htaccess` copies the header, which needs `AllowOverride FileInfo`. Without either, every request is answered 401.

## Errors

The SDK does not throw on a failed request. Tracking methods return `false`, and REST methods return `null` (`false` for `deleteUser()`). `getLastErrors()` lists the reasons, and `getLastResponse()` holds the HTTP response:

```php
if ( $profiles->listProfiles() === null ) {

    print_r( $profiles->getLastErrors() );   // e.g. [ 'The application password in the Authorization header was not accepted.' ]
    echo $profiles->getLastResponse()?->status;   // e.g. 401
}
```

A failed request is also written to PHP's error log, by method and route only, without credentials or visitor data.

## Upgrading from 1.x

SDK 2.0 works with OWA Server 2.0 and later only. For OWA Server 1.14, use SDK 1.2, documented under [[v1-Home]].

Tracking code written for SDK 1.x keeps working: every 1.x tracker method is still there, and none throws. Code that uses the REST API or creates sites has to be rewritten.

| 1.x | 2.0 |
|---|---|
| `createSites()`: `listSites()`, `addSite()` | Removed. Use `createProfiles()`: `listProfiles()`, `addProfile()` |
| API key and auth key | Refused by OWA Server 2.0. Use an [application password](#application-passwords) |
| A delayed transaction's session id | Needs the visitor id too: `addTransaction()` takes it after the session id. See [[Purchases sent later\|Tracker#purchases-sent-later]] |
| `trackAction()`, `trackSyndicationFeed()` | Still work, sent as custom events. New code uses `trackCustomEvent()` |
| `setCustomVar()` | Still works: an event property, or a user property for the `visitor` scope. New code uses `setEventProperty()` and `setUserProperty()` |
| `getCustomVar()`, `deleteCustomVar()` | Do nothing. `getCustomVar()` returns `''` |
| `setProperty()`, `createSiteId()` | Removed. Use `setEventProperty()` and `setUserProperty()`, and the tracking id OWA Server assigns |
| `setPageType()` | Still works. New code uses `setContentGroup()` |
| `setUserName()`, `setUserEmail()` | Still work: the user properties `user_name` and `user_email`. New code uses `setUserProperty()` |
| `setCampaign*Key()`, `addOrganicSearchEngine()`, `trafficAttributionMode`, `campaignAttributionWindow` | Do nothing. OWA Server attributes campaigns from the page URL, by the campaign parameters set on the Property |

The SDK's [README](https://github.com/Open-Web-Analytics/owa-php-sdk#upgrading-from-1x) lists every change.
