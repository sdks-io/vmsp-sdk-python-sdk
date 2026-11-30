
# Command Result Type Enum

Result of the command that was sent to the Charge Point.

## Enumeration

`CommandResultTypeEnum`

## Fields

| Name |
|  --- |
| `ACCEPTED` |
| `CANCELED_RESERVATION` |
| `EVSE_OCCUPIED` |
| `EVSE_INOPERATIVE` |
| `FAILED` |
| `NOT_SUPPORTED` |
| `REJECTED` |
| `TIMEOUT` |
| `UNKNOWN_RESERVATION` |

## Example

```python
from emobilityvmspocpiapis.models.command_result_type_enum import CommandResultTypeEnum

command_result_type = CommandResultTypeEnum.EVSE_INOPERATIVE
```

