
# Regular Hours

Regular recurring operation or access hours.

## Structure

`RegularHours`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `weekday` | `int` | Required | Number of day in the week, from Monday (1) till Sunday (7).<br><br>**Constraints**: `>= 1`, `<= 7` |
| `period_begin` | `str` | Required | Begin of the regular period, in local time, given in hours and minutes. Must be in 24h format with leading zeros. Example "18:15".<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` |
| `period_end` | `str` | Required | End of the regular period, in local time, syntax as for period_begin. Must be later than period_begin.<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` |

## Example

```python
from emobilityvmspocpiapis.models.regular_hours import RegularHours

regular_hours = RegularHours(
    weekday=7,
    period_begin='period_begin4',
    period_end='period_end4'
)
```

