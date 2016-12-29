A Booking Query is an object that structurally represents a storage query.

## Purpose

This structure is used to allow any means of storage and querying method to be used with this library. Storage adapter implementations can choose to interpret this query object however they require; Web storage can convert the object into a series of HTTP request params, SQL storage can format the query into a string, etc.

The query requires only one thing: the definition of a condition that describes what result is desired.

## Properties

### Condition

A `BooleanExpression` that represents what bookings are intended to be retrieved.

The expression is intended to serve as the core of the query by defining the restrictions that must be obeyed for a booking to be retrieved. As such, the evaluation aspect of the expression is not needed - only the hierarchy for formally defining the expression.