You first need to define the following environment variables in your ```.env``` file:

    AWS_ACCOUNT_ID=
    AWS_ACCESS_KEY=
    AWS_SECRET_KEY=
    AWS_REGION=

For Lumen, if you will use the default ARN structure which includes the app name and the broadcast topic, remember to set your ```APP_NAME``` environment variable in the ```.env``` file if it doesn't already exist:

    APP_NAME=Laravel

# Sending broadcasts

At this point you can receive notifications from SNS, but to send them from this application you'll need to follow the below.

While you're in the ```.env``` file, you can change the ```BROADCAST_DRIVER``` variable as follows (optional, you will need to configure this on your broadcasts elsewhere otherwise):

    BROADCAST_DRIVER=sns

## Laravel

Then edit the ```config/broadcasting.php``` file, and add the following in the ```connections``` section:

```php
'sns' => [
    'driver' => 'sns',
],
```

## Lumen

Add the following to your ```bootstrap/app.php``` file **after** ```$app->register(Mitchdav\SNS\LumenProvider::class);```:

```php
config([
	'broadcasting' => [

		/*
		|--------------------------------------------------------------------------
		| Default Broadcaster
		|--------------------------------------------------------------------------
		|
		| This option controls the default broadcaster that will be used by the
		| framework when an event needs to be broadcast. You may set this to
		| any of the connections defined in the "connections" array below.
		|
		| Supported: "pusher", "redis", "log", "null"
		|
		*/

		'default' => env('BROADCAST_DRIVER', 'null'),

		/*
		|--------------------------------------------------------------------------
		| Broadcast Connections
		|--------------------------------------------------------------------------
		|
		| Here you may define all of the broadcast connections that will be used
		| to broadcast events to other systems or over websockets. Samples of
		| each available type of connection are provided inside this array.
		|
		*/

		'connections' => [

			'sns' => [
				'driver' => 'sns',
			],

		],

	],
]);
```