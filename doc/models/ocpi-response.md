
# OCPI Response

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | `Any` | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser
import jsonpickle

from emobilityvmspocpiapis.models.ocpi_response import OCPIResponse

ocpi_response = OCPIResponse(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message2',
    data=jsonpickle.decode('{"key1":"val1","key2":"val2"}')
)
```

