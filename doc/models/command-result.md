
# Command Result

Result of the command request as sent by the Charge Point to the CPO,
forwarded to the eMSP.

## Structure

`CommandResult`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result` | [`CommandResultTypeEnum`](../../doc/models/command-result-type-enum.md) | Required | Result of the command that was sent to the Charge Point. |
| `message` | [`List[DisplayText]`](../../doc/models/display-text.md) | Optional | Human-readable description of the reason (if one can be provided), multiple languages can be provided. |

## Example

```python
from emobilityvmspocpiapis.models.command_result import CommandResult
from emobilityvmspocpiapis.models.command_result_type_enum import CommandResultTypeEnum
from emobilityvmspocpiapis.models.display_text import DisplayText

command_result = CommandResult(
    result=CommandResultTypeEnum.EVSE_INOPERATIVE,
    message=[
        DisplayText(
            language='language2',
            text='text0'
        )
    ]
)
```

