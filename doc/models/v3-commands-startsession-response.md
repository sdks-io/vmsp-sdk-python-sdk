
# V3 Commands STARTSESSION Response

## Structure

`V3CommandsSTARTSESSIONResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`CommandResponse1`](../../doc/models/command-response-1.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.command_response_1 import CommandResponse1
from emobilityvmspocpiapis.models.command_response_type_enum import CommandResponseTypeEnum
from emobilityvmspocpiapis.models.display_text import DisplayText
from emobilityvmspocpiapis.models.v_3_commands_startsession_response import V3CommandsSTARTSESSIONResponse

v_3_commands_start_session_response = V3CommandsSTARTSESSIONResponse(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message6',
    data=CommandResponse1(
        result=CommandResponseTypeEnum.ACCEPTED,
        timeout=58,
        message=[
            DisplayText(
                language='language2',
                text='text0'
            ),
            DisplayText(
                language='language2',
                text='text0'
            ),
            DisplayText(
                language='language2',
                text='text0'
            )
        ]
    )
)
```

