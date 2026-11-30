
# OCPI Command Response

## Structure

`OCPICommandResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Optional | OCPI status code, any value other than 1000 indicates an error. |

## Example

```python
from emobilityvmspocpiapis.models.ocpi_command_response import OCPICommandResponse

ocpi_command_response = OCPICommandResponse(
    status_code=2001
)
```

