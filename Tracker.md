The Tracker client can be used to add web analytics tracking functions to your application.

## Creating a Tracker Client

```php
<?php require_once('owa-php-sdk/owa-autoloader.php');

$config = [
    'instance_url' => 'http://your.domain.com/owa/'
];

$sdk = new OwaSdk\sdk($config);
$tracker = $sdk->createTracker();
?>
```

