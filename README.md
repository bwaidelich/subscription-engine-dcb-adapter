# DCB event store adapter for the Subscription Engine

[![Latest version](https://img.shields.io/packagist/v/wwwision/subscription-engine-dcb-adapter)](https://packagist.org/packages/wwwision/subscription-engine-dcb-adapter)
[![License](https://img.shields.io/packagist/l/wwwision/subscription-engine-dcb-adapter)](./LICENSE)

**Keep your projections up to date with the events of a [wwwision/dcb-eventstore](https://github.com/bwaidelich/dcb-eventstore).**

This package connects the event store to the [Subscription Engine](https://github.com/bwaidelich/subscription-engine). Your subscribers receive each event as a `SequencedEvent`.

## Installation

Install the adapter together with an event store implementation and a [subscription store](https://github.com/bwaidelich/subscription-engine#which-packages-do-i-need), for example:

```bash
composer require wwwision/subscription-engine-dcb-adapter wwwision/dcb-eventstore-doctrine wwwision/subscription-engine-doctrine
```

## Usage

```php
<?php

declare(strict_types=1);

use Doctrine\DBAL\DriverManager;
use Doctrine\DBAL\Tools\DsnParser;
use Wwwision\DCBEventStore\Event\Event;
use Wwwision\DCBEventStore\Event\Events;
use Wwwision\DCBEventStore\SequencedEvent\SequencedEvent;
use Wwwision\DCBEventStoreDoctrine\DoctrineEventStore;
use Wwwision\SubscriptionEngine\Subscriber\Subscriber;
use Wwwision\SubscriptionEngine\Subscriber\Subscribers;
use Wwwision\SubscriptionEngine\Subscription\RunMode;
use Wwwision\SubscriptionEngine\SubscriptionEngine;
use Wwwision\SubscriptionEngineDcbAdapter\DcbEventStoreAdapter;
use Wwwision\SubscriptionEngineDoctrine\DoctrineSubscriptionStore;

require __DIR__ . '/vendor/autoload.php';

$connection = DriverManager::getConnection((new DsnParser())->parse('pdo-sqlite:///' . __DIR__ . '/demo.sqlite'));
$eventStore = DoctrineEventStore::create($connection, eventTableName: 'events');

$engine = new SubscriptionEngine(
    eventStoreAdapter: new DcbEventStoreAdapter($eventStore),
    subscriptionStore: new DoctrineSubscriptionStore($connection, tableName: 'subscriptions'),
    subscribers: Subscribers::fromArray([
        Subscriber::create(
            id: 'some-projection',
            handler: fn (SequencedEvent $event) => print("Projecting {$event->event->type->value} at position {$event->position->value}\n"),
            reset: fn () => print("Resetting projection for replay\n"),
        ),
        Subscriber::create(
            id: 'some-process',
            handler: fn (SequencedEvent $event) => print("Invoking process for {$event->event->type->value}\n"),
            runMode: RunMode::FROM_NOW,
            setup: fn () => print("Setting up process\n"),
        ),
    ]),
);

// Once per deployment
$eventStore->setup();
$engine->setup();
$engine->boot();

// Store an event and pass it to the subscribers
$eventStore->append(Events::fromArray([Event::create('SomethingHappened', '{"foo": "bar"}')]));
$engine->catchUpActive();
```

```console
Setting up process
Invoking process for SomethingHappened
Projecting SomethingHappened at position 1
```

## Filtered subscribers

A subscriber can declare a `Query` as filter to receive only matching events:

```php
use Wwwision\DCBEventStore\Query\Query;
use Wwwision\DCBEventStore\Query\QueryItem;

Subscriber::create(
    id: 'orders',
    handler: $handler,
    filter: Query::fromItems(QueryItem::create(eventTypes: ['OrderPlaced', 'OrderCancelled'])),
);
```

Query items with `onlyLastEvent` are not supported. See [Filtered subscribers](https://github.com/bwaidelich/subscription-engine/blob/main/docs/how-it-works.md#filtered-subscribers) for how the engine applies filters.

## Subscribers that append events

A subscriber can react to an event by appending new ones. If the process is killed after that, but before the progress of the subscription is saved, the event is [handled again](https://github.com/bwaidelich/subscription-engine/blob/main/docs/how-it-works.md#what-is-guaranteed) and the new events would be appended twice.

To prevent that, tag the new events with the subscriber and the position of the event that caused them, for example `reaction:request-payment:1234`, and only append them if there is no event with that tag yet.

> [!NOTE]
> `DoctrineEventStore` can't append events within a transaction. Create the event store with a different connection than the subscription store. With SQLite, they also need separate database files.

### Without a domain rule

A reaction always comes after its cause, so only events after that position have to be checked:

```php
use Wwwision\DCBEventStore\AppendCondition\AppendCondition;
use Wwwision\DCBEventStore\Event\Event;
use Wwwision\DCBEventStore\Exceptions\ConditionalAppendFailed;
use Wwwision\DCBEventStore\Query\Query;
use Wwwision\DCBEventStore\Query\QueryItem;
use Wwwision\DCBEventStore\SequencedEvent\SequencedEvent;
use Wwwision\SubscriptionEngine\Subscriber\Subscriber;

Subscriber::create(
    id: 'request-payment',
    handler: function (SequencedEvent $cause) use ($eventStore): void {
        $orderId = json_decode($cause->event->data->value, true)['orderId'];
        $reactionTag = "reaction:request-payment:{$cause->position->value}";
        try {
            $eventStore->append(
                Event::create('PaymentRequested', ['orderId' => $orderId], tags: ["order:$orderId", $reactionTag]),
                AppendCondition::create(Query::fromItems(QueryItem::create(tags: $reactionTag)), after: $cause->position),
            );
        } catch (ConditionalAppendFailed) {
            // the reaction was appended before
        }
    },
    filter: Query::fromItems(QueryItem::create(eventTypes: 'OrderPlaced')),
);
```

### With a domain rule

If the reaction also depends on other events, `ConditionalAppendFailed` can mean that the reaction exists already, or that one of those events was appended in the meantime. Start over in both cases, the next read tells which one it was.

This subscriber only requests a payment if the order wasn't cancelled:

```php
use Wwwision\DCBEventStore\AppendCondition\AppendCondition;
use Wwwision\DCBEventStore\Event\Event;
use Wwwision\DCBEventStore\Event\Tag;
use Wwwision\DCBEventStore\Exceptions\ConditionalAppendFailed;
use Wwwision\DCBEventStore\Query\Query;
use Wwwision\DCBEventStore\Query\QueryItem;
use Wwwision\DCBEventStore\SequencedEvent\SequencedEvent;
use Wwwision\SubscriptionEngine\Subscriber\Subscriber;

Subscriber::create(
    id: 'request-payment',
    handler: function (SequencedEvent $cause) use ($eventStore): void {
        $orderId = json_decode($cause->event->data->value, true)['orderId'];
        $reactionTag = Tag::fromString("reaction:request-payment:{$cause->position->value}");
        $query = Query::fromItems(
            QueryItem::create(tags: [$reactionTag]),
            QueryItem::create(eventTypes: 'OrderCancelled', tags: "order:$orderId"),
        );
        for ($attempt = 1; ; $attempt++) {
            $alreadyAppended = false;
            $cancelled = false;
            $lastPosition = null;
            foreach ($eventStore->read($query) as $event) {
                $alreadyAppended = $alreadyAppended || $event->event->tags->contain($reactionTag);
                $cancelled = $cancelled || $event->event->type->value === 'OrderCancelled';
                $lastPosition = $event->position;
            }
            // Check this first: The reaction itself could violate a domain rule
            if ($alreadyAppended) {
                return;
            }
            if ($cancelled) {
                return;
            }
            try {
                $eventStore->append(
                    Event::create('PaymentRequested', ['orderId' => $orderId], tags: ["order:$orderId", $reactionTag]),
                    AppendCondition::create($query, after: $lastPosition),
                );
                return;
            } catch (ConditionalAppendFailed $e) {
                if ($attempt === 5) {
                    throw $e;
                }
            }
        }
    },
    filter: Query::fromItems(QueryItem::create(eventTypes: 'OrderPlaced')),
);
```

The last exception is thrown on purpose: The subscription then stops with the status `ERROR` instead of skipping the event.

> [!IMPORTANT]
> Read the reaction tag and the events of the domain rule with a single query, and use the same query for the append condition. If you need several reads, the last position of one of them is not a safe value for `after`. See [chained reads](https://dcb.events/topics/chained-reads/) for what to use instead.

### Good to know

- **Append all events of a reaction at once**, each with the reaction tag. With several `append()` calls, the first one would prevent the others from being repeated. If you can't avoid them, add the step to the tag, for example `reaction:request-payment:1234:reminder`
- **The subscriber is part of the tag**, because otherwise two subscribers reacting to the same event would block each other
- **`reset()` doesn't repeat reactions.** Events that were appended before are skipped when the subscriber handles past events again
- **Keep the name in the tag** if you rename the subscriber. The same goes for the positions: If you import the events into another event store and they change, existing reactions are no longer recognized
- **Tags are more restrictive than subscription ids:** They can't contain dots and are limited to 150 characters. Use a shorter or adjusted name in the tag if necessary
- **Use a `limit`** for [catch-ups](https://github.com/bwaidelich/subscription-engine#process-a-large-backlog-in-batches). Otherwise a process that runs out of memory starts over with the same events every time. This doesn't replace the reaction tag, because a process can still be killed between the two writes

## Next steps

The [guides of the Subscription Engine](https://github.com/bwaidelich/subscription-engine#guides) explain how to rebuild projections, handle failures and more. To process events in the background, see [wwwision/subscription-engine-worker](https://github.com/bwaidelich/subscription-engine-worker).

## Contribution

Contributions in the form of [issues](https://github.com/bwaidelich/subscription-engine-dcb-adapter/issues) or [pull requests](https://github.com/bwaidelich/subscription-engine-dcb-adapter/pulls) are highly appreciated

## License

See [LICENSE](./LICENSE)
