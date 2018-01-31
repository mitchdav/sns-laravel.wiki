Follow the [Laravel instructions](https://laravel.com/docs/5.5/broadcasting), specifically the [Defining Broadcast Events](https://laravel.com/docs/5.5/broadcasting#defining-broadcast-events) section, and you will be able to broadcast to SNS.

An example notification class might look like this:

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class RequestReceived extends Notification implements ShouldQueue, ShouldBroadcast
{
    use Queueable;

    /**
     * @var string $requestId
     */
    private $requestId;

    /**
     * Create a new notification instance.
     *
     * @return void
     */
    public function __construct($requestId)
    {
        $this->requestId = $requestId;
    }

    /**
     * Get the channel or channels to broadcast on.
     *
     * @return string
     */
    public function broadcastOn()
    {
        return 'request-received';
    }

    /**
     * Get the broadcastable representation of the notification.
     *
     * @return array
     */
    public function broadcastWith()
    {
        return [
            'id' => $this->requestId,
        ];
    }
}
```

To broadcast, just fire it as an event as you would with any broadcast:

```php
event(new \App\Notifications\RequestReceived("123"));
```

You will also need to have a queue listener running, which you can do with the following command:

    php artisan queue:work