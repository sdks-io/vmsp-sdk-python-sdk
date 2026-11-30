
# Status Schedule

This type is used to schedule status periods in the future. The eMSP can provide this information to the EV user for trip planning purposes. A period MAY have no end.

## Structure

`StatusSchedule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `period_begin` | `datetime` | Required | Begin of the scheduled period. |
| `period_end` | `datetime` | Optional | End of the scheduled period, if known. |
| `status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.status_enum import StatusEnum
from emobilityvmspocpiapis.models.status_schedule import StatusSchedule

status_schedule = StatusSchedule(
    period_begin=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status=StatusEnum.RESERVED,
    period_end=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
)
```

