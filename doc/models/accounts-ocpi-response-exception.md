
# Accounts OCPI Response Exception

OCPI Response envelope wrapping all successful responses.

## Structure

`AccountsOCPIResponseException`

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
except AccountsOCPIResponseException as e:
    print(e)
except APIException as e:
    print(e)
```

