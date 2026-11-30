
# Hours

Opening and access hours of the location.

## Structure

`Hours`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `twentyfourseven` | `bool` | Required | True to represent 24 hours a day and 7 days a week, except the given exceptions. |
| `regular_hours` | [`List[RegularHours]`](../../doc/models/regular-hours.md) | Optional | Regular hours, weekday-based. Only to be used if twentyfourseven=false, then this field needs to contain at least one RegularHours object. |
| `exceptional_openings` | [`List[ExceptionalPeriod]`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is operating/accessible. Additional to regular_hours. May overlap regular rules. |
| `exceptional_closings` | [`List[ExceptionalPeriod]`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is not operating/accessible. Overwriting regular_hours and exceptional_openings. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.exceptional_period import ExceptionalPeriod
from emobilityvmspocpiapis.models.hours import Hours
from emobilityvmspocpiapis.models.regular_hours import RegularHours

hours = Hours(
    twentyfourseven=False,
    regular_hours=[
        RegularHours(
            weekday=7,
            period_begin='period_begin4',
            period_end='period_end4'
        ),
        RegularHours(
            weekday=7,
            period_begin='period_begin4',
            period_end='period_end4'
        ),
        RegularHours(
            weekday=7,
            period_begin='period_begin4',
            period_end='period_end4'
        )
    ],
    exceptional_openings=[
        ExceptionalPeriod(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        )
    ],
    exceptional_closings=[
        ExceptionalPeriod(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        ),
        ExceptionalPeriod(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        ),
        ExceptionalPeriod(
            period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
        )
    ]
)
```

