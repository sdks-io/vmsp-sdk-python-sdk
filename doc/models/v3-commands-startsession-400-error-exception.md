
# V3 Commands STARTSESSION 400 Error Exception

## Structure

`V3CommandsSTARTSESSION400ErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | `Any` | Optional | Response data object or list of objects. |

## Example

```python
try:
    # make the API call
except V3CommandsSTARTSESSION400ErrorException as e:
    print(e)
except APIException as e:
    print(e)
```

