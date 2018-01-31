Subscriptions allow you to subscribe and receive broadcasts from the SNS topics specified in the topics configuration section. **All subscriptions must first be defined in the topics section.**

You can choose which topics to subscribe to (if any), and which actions to perform when a broadcast is received.

Note that if you are using Lumen and want to use the Log facade, you'll need to uncomment or add the following in your ```bootstrap/app.php``` file:

```php
$app->withFacades();
use Illuminate\Support\Facades\Log;
```

```php
'subscriptions' => [
    'test-broadcast' => [
        // 'controller' => 'App\Http\Controllers\BroadcastController@testBroadcast',
        // 'job'        => 'App\Jobs\TestBroadcastJob',
        'callback' => function (Message $message) {
            // Log::info('Broadcast received from ARN "' . $message->offsetGet('TopicArn') . '" with Message "' . $message->offsetGet('Message') . '".');
        },
    ],

    /*'test-broadcast-arn' => [
        // You can also dispatch an array of actions
        'controller' => [
            'BroadcastController@testBroadcastARN',
        ],
        'job'        => [
            'TestBroadcastARNJob',
        ],
        'callback'   => [
            function (\Aws\Sns\Message $message) {
                // Log::info('Broadcast received from ARN "' . $message->offsetGet('TopicArn') . '" with Message "' . $message->offsetGet('Message') . '".');
            },
        ],
    ],*/
],
```

In each action, the action will be called with a single ```Message``` parameter, which contains the raw message sent by SNS.

An example controller might look like this:

```php
<?php

namespace App\Http\Controllers;

use Aws\Sns\Message;
use Illuminate\Support\Facades\Log;

class BroadcastController extends Controller
{
    public function testBroadcast(Message $message)
    {
        ob_start();
        print_r($message);
        Log::info(ob_get_clean());
    }
}
```

An example job might look like this:

```php
<?php

namespace App\Jobs;

use Aws\Sns\Message;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use Illuminate\Support\Facades\Log;

class TestBroadcastJob implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    /**
     * @var \Aws\Sns\Message
     */
    private $message;

    /**
     * Create a new job instance.
     *
     * @return void
     */
    public function __construct(Message $message)
    {
        $this->message = $message;
    }

    /**
     * Execute the job.
     *
     * @return void
     */
    public function handle()
    {
        ob_start();
        print_r($this->message);
        Log::info(ob_get_clean());
    }
}
```

# Subscription Routes

The service provider will register routes to receive subscription broadcasts which can be configured using a combination of the ```url``` and ```subscriptions.route``` options.

```php
// The base URL for each of the routes, which is used to give SNS the right subscription endpoints
'url' => rtrim(env('APP_URL'), '/'),

'defaults' => [
    'subscriptions' => [
        // This will be the default route for all subscriptions
        'route' => '/sns',
    ],
],

'subscriptions' => [
    'test-broadcast' => [
        // You can override the route on a per-subscription basis
        'route' => '/sns/test-broadcast',
    ],
],
```

You can then list all of your routes with Laravel's ```route:list``` command:

    php artisan route:list