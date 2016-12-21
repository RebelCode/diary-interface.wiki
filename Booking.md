A "booking", described by [`BookingInterface`][1], represents a period of time that is registered in the system as a reserved by a customer.

## Properties

### ID

A unique _integer_ given to bookings so that they can be uniquely identified and referenced. This is typically auto-assigned and incremented, determined by the storage system used.

### Start

A booking's start date and time as an integer timestamp.

This timestamp is agnostic of any specific timezone; but that is not to say that it is relative to UTC/GMT. Ideally, it should be interpreted as relative to the booking's service provider's timezone. However this is at the liberty of the consumer.

### End

A booking's end date and time as an integer timestamp.

This timestamp is agnostic of any specific timezone; but that is not to say that it is relative to UTC/GMT. Ideally, it should be interpreted as relative to the booking's service provider's timezone. However this is at the liberty of the consumer.

### Meta Data

An associative array that acts as a form of dictionary for consumer-specific data.

There is no limitation on what data can be considered meta. Anything that is related to a booking can be a part of this data set. For example:

* related service
* customer info
* location
* number of people
* chosen seat numbers

[1]: https://github.com/RebelCodecom/diary-interface/blob/master/src/BookingInterface.php