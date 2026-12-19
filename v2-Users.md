The Users client lists, adds and deletes the users of an OWA Server install through its REST API. It needs an [[application password|v2-Home#application-passwords]] whose user has the `edit_users` capability.

```php
$sdk = new OwaSdk\sdk( [
    'instance_url' => 'https://owa.example.com/',
    'credentials'  => [ 'app_password' => '...' ],
] );

$users = $sdk->createUsers();
```

To give a user access to a Property, use the [[Profiles|v2-Profiles#giving-a-user-access]] client.

## Listing users

```php
$list = $users->listUsers();
```

Each user is an array:

| Key | |
|---|---|
| `userId` | The user name |
| `realName` | |
| `emailAddress` | |
| `role` | |
| `created` | When the account was made, Unix time |

It returns `null` on failure, with the reason in `getLastErrors()`.

## Adding a user

```php
$user = $users->addUser( [
    'userId'       => 'jordan',
    'emailAddress' => 'jordan@example.com',
    'role'         => 'analyst',
    'realName'     => 'Jordan Lee',
] );
```

| Param | |
|---|---|
| `userId` | **Required.** The user name they sign in with. Not in use by another user |
| `emailAddress` | **Required.** Where the invitation is sent. Not in use by another user |
| `role` | **Required.** `admin`, `analyst` or `viewer` |
| `realName` | |

The new account has no password: OWA Server emails the user a link to set one. It returns the user, as `listUsers()` lists them, with `invitationSent`, which is `false` when the email could not be sent. On failure it returns `null`, with the reason in `getLastErrors()`.

## Deleting a user

```php
$ok = $users->deleteUser( 'jordan' );
```

Deletes the user, their access to Properties, their application passwords, notifications and favourites. The reports they shared pass to the user deleting them; their other reports are deleted.

It returns `true`, or `false` with the reason in `getLastErrors()`:

| `getLastResponse()->status` | |
|---|---|
| 404 | No user has that user name |
| 422 | The user is the caller, or the only admin account |
