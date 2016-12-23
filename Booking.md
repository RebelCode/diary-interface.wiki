A "booking", described by [`BookingInterface`][1], represents a period of time that is registered in the system and is considered to be reserved.

## Properties

### ID

A unique _integer_ given to bookings so that they can be uniquely identified and referenced. This is typically auto-assigned and incremented, determined by the storage system used.

### Start

A booking's start date and time as an integer timestamp.

This timestamp is agnostic of any specific timezone; but that is not to say that it is relative to UTC/GMT. Ideally, it should be interpreted as relative to the booking's service provider's timezone. However this is at the liberty of the consumer.

### End

A booking's end date and time as an integer timestamp.

This timestamp is agnostic of any specific timezone; but that is not to say that it is relative to UTC/GMT. Ideally, it should be interpreted as relative to the booking's service provider's timezone. However this is at the liberty of the consumer.

[1]: https://github.com/RebelCodecom/diary-interface/blob/master/src/BookingInterface.php