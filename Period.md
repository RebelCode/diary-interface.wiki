A "period", described by [`PeriodInterface`][2], represents a fixed time range: a slice of time with a start and an end point.

## Properties

### Start

The starting point of the time period, as a [`DateTimeInterface`][2] instance.

The start time should be considered as **inclusive**, i.e the exact second represented by the start timestamp lies **inside** the range represented by the period.

### End

The ending point of the time period, as a [`DateTimeInterface`][2] instance.

The start time should be considered as **exclusive**, i.e the exact second represented by the end timestamp lies **outside** the range represented by the period.

[1]: https://github.com/RebelCodecom/diary-interface/blob/master/src/PeriodInterface.php
[2]: https://github.com/RebelCodecom/diary-interface/blob/master/src/DateTimeInterface.php