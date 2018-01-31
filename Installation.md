You can install the library using Composer:

    composer require mitchdav/sns-laravel

The library supports both Laravel and Lumen, and the installation process differs here for each.

# Laravel

Add the following service provider to your ```config/app.php``` file:

```php
Mitchdav\SNS\Provider::class,
```

You can also add the facade if required:

```php
'SNS' => Mitchdav\SNS\Facades\SNS::class,
```

# Lumen

Add the following to your ```bootstrap/app.php``` file:

```php
$app->register(Mitchdav\SNS\LumenProvider::class);
```