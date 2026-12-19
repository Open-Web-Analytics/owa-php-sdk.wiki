The Profiles client lists and adds Observation Profiles, and gives users access to them, through OWA Server's REST API. It needs an [[application password|v2-Home#application-passwords]].

An Observation Profile is one way a Property is tracked, with its own tracking id: the id the [[Tracker|v2-Tracker]] is given with `setSiteId()`. See [Organizations, Properties and Profiles](https://github.com/Open-Web-Analytics/Open-Web-Analytics/wiki/Organizations-Properties-and-Profiles) in the OWA Server wiki.

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/',
    'credentials'  => [ 'app_password' => '...' ],
] );

$profiles = $sdk->createProfiles();
```

Each method returns the `data` of OWA's response, or `null` on failure with the reason in `$profiles->getLastErrors()`.

## Listing Profiles

```php
$list = $profiles->listProfiles();
```

The Profiles the user may see: every live one for an administrator, else those of the Properties the user has been given. Archived Profiles are not listed. The user needs the `view_site_list` capability. Each Profile is an array:

| Key | |
|---|---|
| `profileId` | The tracking id |
| `name` | |
| `propertyId`, `propertyName` | Its Property. `propertyName` is empty when it has none |
| `streamType` | `web` or `app` |
| `domain` | A web Profile's domain |
| `appId` | An app Profile's bundle ID or package name |
| `description` | |

## Adding a Profile

```php
$profile = $profiles->addProfile( [
    'domain'       => 'https://shop.example.com',
    'propertyName' => 'Shop',
] );

$tracker->setSiteId( $profile['profileId'] );
```

The user needs the `edit_sites` capability, and `create_properties` when a new Property is made.

| Param | |
|---|---|
| `domain` | **Required** for a web Profile. An `http://` or `https://` prefix and trailing slashes are dropped |
| `propertyId` | The Property to add the Profile to. Without it, the live Property with the same domain, else a new one |
| `propertyName` | **Required** when a new Property is made: its name |
| `streamType` | `web` (the default) or `app` |
| `appId` | **Required** for an app Profile: its bundle ID or package name |
| `description` | |

It returns the new Profile, as `listProfiles()` lists it. The Profile is named "Observation Profile" and a number. When OWA Server refuses the request, `getLastErrors()` holds its message:

```php
if ( $profile === null ) {

    print_r( $profiles->getLastErrors() );   // [ 'Bundle ID or package name is required.' ]
}
```

## Giving a user access

```php
$result = $profiles->addUser( $profileId, 'jordan' );
```

Gives the user access to the Profile's Property: access to one Profile of a Property is access to the Property. The caller needs the `edit_sites` capability and access to that Property.

| Key | |
|---|---|
| `profileId`, `propertyId` | |
| `user` | The user, as [[listUsers()\|v2-Users#listing-users]] lists them |
| `granted` | `true` when access was given, `false` when the user had it already |
