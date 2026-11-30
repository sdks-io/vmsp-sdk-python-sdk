
# OCPI Unauthorized Response Exception

## Structure

`OCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Optional | OCPI status code. |
| `status_message` | `str` | Optional | Human-readable error description. |
| `timestamp` | `datetime` | Optional | - |

## Example

```python
try:
    # make the API call
except OCPIUnauthorizedResponseException as e:
    print(e)
except APIException as e:
    print(e)
```

