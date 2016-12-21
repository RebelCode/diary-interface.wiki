The [`DiaryInterface`][1] interface defines the core API of the library, which mainly focuses on managing bookings.

By its design, the [`DiaryInterface`][1] also serves as the main entry point - a "hub" entity of sorts. Implementations are free to separate this entity from the actual logic and storage abstraction but interaction between the consuming software and the library should be done via a class that implements this interface.

## Querying

Generic querying of bookings is done by calling [`DiaryInterface::queryBookings($query)`][2].

The `$query` parameter is not bound to any form of query construct such as a string of class. Implementations are to be responsible of defining the exact requirements and handling this parameter.

An important thing to keep in mind is that this package does not rely on any form of storage, nor does it use storage abstraction. Consumers are encouraged to create an intermediate package that abstracts storage procedures if the consuming software is to be storage-agnostic as well.

[1]: https://github.com/RebelCodecom/diary-interface/blob/master/src/DiaryInterface.php
[2]: https://github.com/RebelCodecom/diary-interface/blob/master/src/DiaryInterface.php#L32