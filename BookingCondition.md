A [`BookingCondition`][1] represents a boolean expression that serves as a query condition for a bookings query.

## Purpose

Booking conditions exist as properties of booking queries and are meant to structurally define the query condition that specifies what the query results should be.

As an extension of a `BooleanExpression`, consumers are allowed to use any child terms and sub-expressions - however it should be noted that to prevent undesirable behavior, the storage adapter should incorporate some form of query validation to assert that the query does not contain any unsupported terms.

Storage adapters should also be able to format this structure into other types such as strings, as part of a `BookingQuery` instance.
