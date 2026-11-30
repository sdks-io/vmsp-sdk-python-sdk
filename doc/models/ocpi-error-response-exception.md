
# OCPI Error Response Exception

## Structure

`OCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `Any` | Optional | Optional additional error information.<br>Content is not strictly defined by OCPI and may be null. |
| `status_code` | `int` | Optional | OCPI status code.<br>Any value other than 1000 indicates an error. |
| `status_message` | `str` | Optional | Human-readable description of the error. |
| `timestamp` | `datetime` | Optional | Timestamp when the error occurred. |

## Example

```python
try:
    # make the API call
except OCPIErrorResponseException as e:
    print(e)
except APIException as e:
    print(e)
```

