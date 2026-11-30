# Commands Callback

```python
commands_callback_controller = client.commands_callback
```

## Class Name

`CommandsCallbackController`


# Sender Post Command Result

The MSP receives the asynchronous result of a previously sent command.
The URL to this endpoint is provided in the response_url field of each command request.
The path shown here is a typical implementation pattern.

```python
def sender_post_command_result(self,
                              x_request_id,
                              x_correlation_id,
                              uid,
                              body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_request_id` | `str` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `x_correlation_id` | `str` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `uid` | `str` | Template, Required | Unique ID relating to the original command request. |
| `body` | [`CommandResult`](../../doc/models/command-result.md) | Body, Required | - |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```python
x_request_id = 'X-Request-ID2'

x_correlation_id = 'X-Correlation-ID2'

uid = 'uid0'

body = CommandResult(
    result=CommandResultTypeEnum.TIMEOUT
)

result = commands_callback_controller.sender_post_command_result(
    x_request_id,
    x_correlation_id,
    uid,
    body
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |

