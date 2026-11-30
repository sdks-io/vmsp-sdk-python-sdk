
# Accounts OCPI Error Response Exception

## Structure

`AccountsOCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `Any` | Optional | - |
| `status_code` | `int` | Optional | - |
| `status_message` | `str` | Optional | - |
| `timestamp` | `datetime` | Optional | - |

## Example

```python
try:
    # make the API call
except AccountsOCPIErrorResponseException as e:
    print(e)
except APIException as e:
    print(e)
```

