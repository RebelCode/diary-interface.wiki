A "datetime" represents a specific point in time and is described by [`DateTimeInterface`][1].

## Purpose

The purpose of defining a custom DateTime concept in Diary is to support any library that the consumer wishes to utilize for time handling. This is required because the builtin PHP [`DateTimeInterface`][2] cannot be extended by other interfaces or implemented by concrete classes.

Consumers will need to be responsible for extending their chosen DateTime implementation and implementing this interface to make it compatible.

## Specification

Since almost all implementations of time handling libraries and utilities provide means of retrieving a timestamp representation of a DateTime instance, the [`DateTimeInterface`][1] need only specify a [`getTimestamp()`][3] method.

This should ensure compatibility will any chosen library or utility.

[1]: https://github.com/RebelCodecom/diary-interface/blob/master/src/DateTimeInterface.php
[2]: http://php.net/manual/en/class.datetimeinterface.php
[3]: https://github.com/RebelCodecom/diary-interface/blob/master/src/DateTimeInterface.php#L19