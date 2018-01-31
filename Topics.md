Topics are the SNS topics you will interact with, through sending, receiving, or both. Each topic needs to have a name and some way to resolve to an ARN.

There are many configuration options to provide these, as follows:

```php
'topics' => [
    // The ARN will be formed using environment variables
    'test-broadcast',

    // You can also define how the ARN should be formed (this is how the first example works)
    'test-broadcast-array' => [
        'region'  => env('AWS_REGION'),
        'id'      => env('AWS_ACCOUNT_ID'),
        'prefix'  => str_slug(env('APP_NAME')),
        'joiner'  => '_',
        'formARN' => function ($region, $id, $prefix, $joiner, $topic) {
            // This default joiner will form ARNs similar to arn:aws:sns:us-east-2:1234567890:app-name_test-broadcast
            $output = 'arn:aws:sns:' . $region . ':' . $id . ':';

            if (!empty($prefix)) {
                $output .= $prefix . $joiner;
            }

            return $output . $topic;
        },
    ],

    // You can also define the ARN directly
    'test-broadcast-arn'   => 'arn:aws:sns:us-east-2:1234567890:test-broadcast-arn',
],
```