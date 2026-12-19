The Tracker client sends tracking events from your application to OWA Server. It needs no credentials. Its methods have the names and arguments of the [JavaScript tracker's commands](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Javascript-Tracker).

## Creating a Tracker client

```php
<?php
require_once 'owa-php-sdk/owa-autoloader.php';   // or Composer's vendor/autoload.php

$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/',
] );

$tracker = $sdk->createTracker();
$tracker->setSiteId( '9ceefbab8a804bc03cb0be196abe12f8' );
```

**Track before any output is sent.** The tracker sets the same `owa_*` cookies as OWA's JavaScript tracker, so a visitor tracked by both keeps one visitor id and one session. Cookies cannot be set once output has started.

### Settings

| Key | Default | |
|---|---|---|
| `cookie_domain` | the request host, `www.` removed | see [Cookie domain](#cookie-domain) |
| `session_length` | `1800` | seconds of inactivity that end a session |
| `cookie_persistence` | `true` | `false` makes every cookie a session cookie |
| `respect_do_not_track` | `true` | see [Do Not Track and Global Privacy Control](#do-not-track-and-global-privacy-control) |

## The tracking id

Every event is sent to one Observation Profile, named by its tracking id. In OWA it is on **Settings → Profiles**, on the Profile's **Details** tab. The [[Profiles|v2-Profiles]] client lists and adds Profiles.

```php
$tracker->setSiteId( '9ceefbab8a804bc03cb0be196abe12f8' );
```

## Page views

```php
$tracker->setPageTitle( 'Italian Chicken Soup' );
$tracker->setContentGroup( 'recipe' );
$tracker->trackPageView();
```

| Method | |
|---|---|
| `setPageTitle( $title )` | The page's title, usually its HTML `<title>` |
| `setContentGroup( $group )` | A group for the page, such as `article` or `product`. Reported as the **Content Group** dimension |

The page URL is the current request's URL, and the referrer its `Referer` header. Campaign parameters in the URL, such as `utm_source` and `utm_medium`, are read by OWA Server.

## Custom events

```php
$tracker->trackCustomEvent( 'recipe_print', [ 'eps_recipe' => 'Italian Chicken Soup', 'epn_servings' => 4 ] );
```

| Param | |
|---|---|
| `$event_name` | **Required.** Starts with a letter and holds only letters, digits and underscores, at most 40 characters. OWA's own event names, such as `page_view`, `purchase` and `click`, and names starting `owa_` are refused |
| `$properties` | Properties for this event only, sent under the names given. A custom property's name carries its prefix: `eps_` for text, `epn_` for a number |

A refused name sends nothing, returns `false`, and puts the reason in `getLastErrors()`. Custom events are reported under **Events**; see [Custom Events](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Custom-Events) in the OWA Server wiki.

## Site search

On a site-search results page:

```php
$tracker->trackSiteSearch();
```

It sends a `view_search_results` event with the search term, read from the first of the page URL's query parameters `q`, `s`, `search`, `query` and `keyword` that has a value. On any other page it sends nothing and returns `false`. To read other parameters:

```php
$tracker->setSearchQueryParams( [ 'term', 'q' ] );   // tried in this order

// or for one call
$tracker->trackSiteSearch( [ 'term' ] );
```

## Properties

Properties set on the tracker are sent with every event it sends afterwards.

| Method | |
|---|---|
| `setEventProperty( $name, $value )` | A custom event property |
| `setUserProperty( $name, $value )` | A custom user property: OWA Server records it against the visitor |
| `setUserId( $id )` | Your own id for a signed-in person. Kept in the visitor cookie until `setUserId()`, which a sign-out should call |
| `setCurrency( $code )` | The ISO 4217 code of the amounts sent, such as `EUR` |
| `setConsentState( $state )` | `granted` or `denied`. Other values are ignored |

A property name starts with a letter and holds only letters, digits and underscores, at most 40 characters. `setEventProperty()` and `setUserProperty()` return `false` for any other name and set nothing. A string value is sent as text, an integer or float as a number.

```php
$tracker->setUserId( (string) $account->id );
$tracker->setUserProperty( 'plan', 'pro' );
$tracker->setEventProperty( 'section', 'shop' );
```

## Purchases and refunds

Send a purchase from the order confirmation:

```php
$tracker->trackPurchase( [
    'transaction_id' => 'T-1001',
    'value'          => 30.00,
    'tax'            => 2.40,
    'shipping'       => 5.00,
    'currency'       => 'EUR',
    'affiliation'    => 'My Online Store',
    'coupon'         => 'SPRING',
    'items'          => [
        [ 'item_id' => 'SKU-1', 'item_name' => 'Mug', 'item_category' => 'Kitchen', 'price' => 15.00, 'quantity' => 2 ],
    ],
] );
```

| Key | |
|---|---|
| `transaction_id` | **Required.** The order's id from your store. Without it, nothing is sent |
| `value` | The order's value **without** tax and shipping |
| `tax`, `shipping` | |
| `currency` | Without it, the tracker's `setCurrency()`, else the Property's currency |
| `affiliation` | The store or channel the order came from |
| `coupon` | |
| `items` | The products ordered |
| `visitor_id`, `session_id` | For a purchase sent later; see [Purchases sent later](#purchases-sent-later) |

| Item key | |
|---|---|
| `item_id` | The product's SKU |
| `item_name` | |
| `item_category`, `item_brand`, `item_variant`, `coupon` | |
| `price` | The price of one |
| `quantity` | |
| `discount` | |

An item with neither `item_id` nor `item_name` is dropped. Amounts may be strings, ints or floats.

A refund names the purchase's `transaction_id`. Without `items`, the whole purchase is refunded:

```php
$tracker->trackRefund( [ 'transaction_id' => 'T-1001', 'value' => 30.00, 'currency' => 'EUR' ] );

// part of it
$tracker->trackRefund( [
    'transaction_id' => 'T-1001',
    'value'          => 15.00,
    'items'          => [ [ 'item_id' => 'SKU-1', 'price' => 15.00, 'quantity' => 1 ] ],
] );
```

The reports these feed are on [Ecommerce Tracking](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Ecommerce-Tracking) in the OWA Server wiki.

### Purchases sent later

A payment confirmed after the visitor has left, by a payment webhook or a cron job, has no visitor cookies to read. Store the visitor id and session id with the order while the visitor is on your site:

```php
$tracker->trackPageView();

$order->owa_visitor_id = $tracker->getVisitorId();
$order->owa_session_id = $tracker->getSessionId();
```

Pass both when the payment is confirmed:

```php
$tracker->setSiteId( '9ceefbab8a804bc03cb0be196abe12f8' );

$tracker->trackPurchase( [
    'transaction_id' => $order->id,
    'value'          => $order->total,
    'visitor_id'     => $order->owa_visitor_id,
    'session_id'     => $order->owa_session_id,
] );
```

| | |
|---|---|
| Recorded in | the visitor's session |
| Recorded at | the time it is sent |
| Sent with | neither the current request's cookies, nor its IP address or user agent. To record the visitor's, store them with the ids and call `setIpAddress()` and `setUserAgent()` first |
| Without both ids | nothing is sent. `getLastErrors()` and PHP's error log name a missing one |

`getVisitorId()` and `getSessionId()` return `null` until the tracker has tracked an event or read the visitor's cookies.

## The visitor's IP address and user agent

OWA Server reads the IP address, user agent and language from the HTTP request it receives, never from event properties. The tracker forwards the visitor's as request headers:

| Header | Sent from |
|---|---|
| `User-Agent` | `setUserAgent()`, else the visitor's `User-Agent` |
| `X-Forwarded-For` | `setIpAddress()`, else the incoming `X-Forwarded-For` chain plus `REMOTE_ADDR` |
| `Accept-Language` | the visitor's `Accept-Language` |
| `Sec-Fetch-Site`, `Sec-Fetch-Mode`, `Sec-Fetch-Dest`, `Sec-CH-UA`, `Sec-CH-UA-Mobile`, `Sec-CH-UA-Platform`, `Accept-Encoding` | the visitor's, when sent |
| `Referer` | the page's origin, such as `https://www.example.com/` |

OWA Server takes the rightmost address in `X-Forwarded-For` that is neither private nor a trusted proxy. **Add the address of the server running the SDK to `OWA_TRUSTED_PROXIES`** in OWA's `owa-config.php`, with the addresses of any public proxy or CDN in front of your site. Otherwise OWA records one of those as the visitor's address. A server that reaches OWA from a private address needs no entry. See [Trusted Proxies](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Privacy#trusted-proxies) in the OWA Server wiki.

When your application knows the visitor's address, pass it:

```php
$tracker->setIpAddress( $clientIp );
$tracker->setUserAgent( $clientUserAgent );
```

### Geolocation

OWA resolves location from the IP address. Turn on the **MaxMind GeoIP** module in OWA. The SDK needs no configuration.

## Cookie domain

On a host that starts with `www.` (`www.example.com`), the tracker strips `www.` and sets its cookies on `example.com`. On any other host (`shop.example.com`), it uses the full host.

To use another domain, for example one shared by several sub domains, set it explicitly. An explicit domain is used as given, `www.` included.

```php
$tracker->setCookieDomain( 'example.com' );
```

The `cookie_domain` setting does the same at creation. Use the cookie domain your OWA JavaScript tracking tag uses, so the two share a visitor.

## Return values

Every tracking method returns `true` when OWA Server received the request, and `false` when nothing was sent or the request failed. `getLastErrors()` says why:

| `getLastErrors()` | From |
|---|---|
| `No site id set. Call setSiteId() before tracking.` | every tracking method |
| `Event name ... refused: ...`, `Property name ... refused: ...` | `trackCustomEvent()` |
| `Not sent: a purchase needs a transaction_id.` | `trackPurchase()`, `trackRefund()` |
| `Not sent: the event has no visitor_id.` | a [purchase sent later](#purchases-sent-later) without both ids |
| `HTTP 503`, a connection error | a failed request |

OWA Server answers before it processes an event, so `true` confirms receipt, not that the event was stored. OWA does not store an event for a tracking id it does not have, from an address it excludes, or that its spam detection refuses.

## Do Not Track and Global Privacy Control

Like OWA's JavaScript tracker, the tracker does not track a browser that sends `DNT: 1` or `Sec-GPC: 1`. It sends nothing, returns `false`, and expires the `owa_*` tracking cookies. To track regardless:

```php
$tracker = $sdk->createTracker( [ 'respect_do_not_track' => false ] );
```
