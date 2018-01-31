# sns:create {topic?}

This command allows you to create all of the topics specified in the ```topics``` section. If the topics already exist, they will not be effected, so it is beneficial to run this command when your system first boots up to make sure that the expected topics exist.

    php artisan sns:create

You can also specify to create only a single topic by providing the name of the topic as specified in the ```topics``` section.

    php artisan sns:create test-broadcast


# sns:delete {topic?}

This command allows you to delete all of the topics specified in the ```topics``` section. This is useful for testing the system, but it is hard to see where this would be used often in production.

    php artisan sns:delete

You can also specify to create only a single topic by providing the name of the topic as specified in the ```topics``` section.

    php artisan sns:delete test-broadcast

# sns:subscribe {topic?} {--create}

This command allows you to subscribe to all of the topics specified in the ```subscriptions``` section. If the specified endpoint is already subscribed to the topic, it will not be effected nor duplicated, so it is beneficial to run this command when your system first boots up to make sure that the expected subscription exist.

    php artisan sns:subscribe

You can also specify to subscribe to a single topic by providing the name of the topic as specified in the ```topics``` section.

    php artisan sns:subscribe test-broadcast

You can also specify to create the topics first if they do not exist, using the ```--create``` option.

    php artisan sns:subscribe --create

    # or

    php artisan sns:subscribe test-broadcast --create

# sns:unsubscribe {topic?} {--delete}

This command allows you to unsubscribe to all of the topics specified in the ```subscriptions``` section. This is useful for testing the system, but it is hard to see where this would be used often in production.

    php artisan sns:unsubscribe

You can also specify to unsubscribe to a single topic by providing the name of the topic as specified in the ```topics``` section.

    php artisan sns:unsubscribe test-broadcast

You can also specify to delete the topics after unsubscribing, using the ```--delete``` option.

    php artisan sns:unsubscribe --delete

    # or

    php artisan sns:unsubscribe test-broadcast --delete