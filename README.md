# Restaurant Orders: CQRS and Event Sourcing with Axon

A Spring Boot demo that applies CQRS (Command Query Responsibility Segregation) and event sourcing to a simple order flow using the Axon Framework. Orders are placed, confirmed and shipped through commands; each command produces an event; a separate query side builds a read model from those events.

## How it works

- **Commands** (`commands/`): `PlaceOrderCommand`, `ConfirmOrderCommand`, `ShipOrderCommand`.
- **Aggregate** (`OrderAggregate`): handles the commands and applies events. Its state is rebuilt from events through `@EventSourcingHandler` methods.
- **Events** (`events/`): `OrderPlacedEvent`, `OrderConfirmedEvent`, `OrderShippedEvent`.
- **Query side** (`queryModels/`): `OrderedProductEventHandler` listens for `OrderPlacedEvent`, keeps an in-memory list of ordered products and answers `FindAllOrderedProductsQuery`.
- **REST layer** (`OrderRestEndpoint`): sends commands through Axon's `CommandGateway` and queries through `QueryGateway`.

## API endpoints

| Method | Path | Description |
| --- | --- | --- |
| POST | `/place-order` | Place an order. The request body is the product name. |
| POST | `/ship-order` | Place, confirm and ship an order in one call. The request body is the product name. |
| GET | `/all-orders` | List all ordered products from the query model |

## Tests

`OrderAggregateTest` uses Axon's `AggregateTestFixture` to check that:

- placing an order produces an `OrderPlacedEvent`
- shipping an unconfirmed order throws `UnconfirmedOrderException`
- shipping a confirmed order produces an `OrderShippedEvent`

The unconfirmed-order check is currently commented out in `OrderAggregate`, so that test is expected to fail until it is restored.

## Tech stack

- Java 11
- Spring Boot 2.4.5 (Web, AMQP, Data MongoDB)
- Axon Framework 4.1.2 (`axon-spring-boot-starter`, `axon-test`) and the Axon MongoDB extension
- Lombok
- Maven (wrapper included)

## Getting started

Prerequisites:

- JDK 11
- Axon Server running locally (default port 8124), since `axon-spring-boot-starter` connects to it by default
- MongoDB on `localhost:27017` (configured as `spring.data.mongodb.uri` in `application.properties`)

Run the app:

```bash
./mvnw spring-boot:run
```

Try it:

```bash
curl -X POST localhost:8080/place-order -H "Content-Type: text/plain" -d "Deluxe Chair"
curl localhost:8080/all-orders
```

Run the tests:

```bash
./mvnw test
```
