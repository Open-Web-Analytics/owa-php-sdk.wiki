The Sites client lists and adds the tracked sites of an OWA Server install through its REST API. It needs [credentials](v1-Home#credentials).

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/owa/',
    'credentials'  => [ 'api_key' => '...', 'auth_key' => '...' ],
] );

$sites = $sdk->createSites();
```

Both methods return the `data` of OWA's response, or `null` on failure with the reasons in `$sites->getLastErrors()`.

## Listing sites

```php
$list = $sites->listSites();
```

`GET /base/v1/sites`. Any OWA user may call it (`view_site_list`); it returns only the sites that user may see. A read-only application password is enough.

## Adding a site

```php
$site = $sites->addSite( [
    'domain' => 'https://shop.example.com',
    'name'   => 'Shop',
] );

echo $site['site_id'];   // pass this to $tracker->setSiteId()
```

`POST /base/v1/sites`. The user needs the `edit_sites` capability, and an application password must be read and write.

| Param | |
|---|---|
| `domain` | **Required** for a web stream. The site's URL |
| `protocol` | prefixed to `domain`, e.g. `https://` when `domain` is a bare host |
| `name` | **Required** unless `propertyId` names an existing property |
| `description` | |
| `site_family` | |
| `propertyId` | adds the site as a stream of an existing property |
| `streamType` | `web` (the default) or `app` |
| `appId` | **Required** for an app stream |

OWA Server answers a missing or invalid param with HTTP 422; `getLastErrors()` then holds its validation messages:

```php
if ( $site === null ) {
    print_r( $sites->getLastErrors() );   // [ 'A name is needed -- it is what the new Property will be called.' ]
}
```

OWA 1.14 does not reject a duplicate domain. Each call creates a new site, so check `listSites()` first if the call may repeat.
