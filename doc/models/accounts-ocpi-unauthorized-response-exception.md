
# Accounts OCPI Unauthorized Response Exception

## Structure

`AccountsOCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Optional | - |
| `status_message` | `str` | Optional | - |
| `timestamp` | `datetime` | Optional | - |

## Example

```python
try:
    # make the API call
except AccountsOCPIUnauthorizedResponseException as e:
    print(e)
except APIException as e:
    print(e)
```

