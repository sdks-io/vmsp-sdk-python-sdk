
# Exceptional Period

Specifies one exceptional period for opening or access hours.

## Structure

`ExceptionalPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `period_begin` | `datetime` | Required | Begin of the exception. In UTC, time_zone field of the Location can be used to convert to local time. |
| `period_end` | `datetime` | Required | End of the exception. In UTC, time_zone field of the Location can be used to convert to local time. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.exceptional_period import ExceptionalPeriod

exceptional_period = ExceptionalPeriod(
    period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
)
```

