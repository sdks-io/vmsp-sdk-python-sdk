
# Getting Started with eMobility VMSP OCPI APIs

## Introduction

eMobility VMSP OCPI APIs. This set of APIs are for North Americas Region. These set of APIs lets you manage

- Find & get list of all EV locations.
- Get updates on the status of the charger on updated locations.
- Manage CDRs (Charge Detail Records).
- Manage tariffs and pricing information.
- Manage accounts and their details.

## Install the Package

The package is compatible with Python versions `3.7+`.
Install the package from PyPi using the following pip command:

```bash
pip install vmsp-sdk==1.0.0
```

You can also view the package at:
https://pypi.python.org/pypi/vmsp-sdk/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `"api-test.shell.com/na/ev"` |
| environment | [`Environment`](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| http_client_instance | `Union[Session, HttpClientProvider]` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ["GET", "PUT"]** |
| proxy_settings | [`ProxySettings`](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| bearer_authorization_credentials | [`BearerAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |
| ocpi_authorization_credentials | [`OcpiAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The credential object for Custom Header Signature |

The API client can be initialized as follows:

### Code-Based Client Initialization

```python
from emobilityvmspocpiapis.configuration import Environment
from emobilityvmspocpiapis.emobilityvmspocpiapis_client import EmobilityvmspocpiapisClient
from emobilityvmspocpiapis.http.auth.bearer_authorization import BearerAuthorizationCredentials
from emobilityvmspocpiapis.http.auth.ocpi_authorization import OcpiAuthorizationCredentials
from emobilityvmspocpiapis.models.url_enum import UrlEnum

client = EmobilityvmspocpiapisClient(
    bearer_authorization_credentials=BearerAuthorizationCredentials(
        access_token='AccessToken'
    ),
    ocpi_authorization_credentials=OcpiAuthorizationCredentials(
        authorization='Authorization'
    ),
    environment=Environment.PRODUCTION,
    url=UrlEnum.ENUM_APITESTSHELLCOMNAEV
)
```

### Environment-Based Client Initialization

```python
from emobilityvmspocpiapis.emobilityvmspocpiapis_client import EmobilityvmspocpiapisClient

# Specify the path to your .env file if it’s located outside the project’s root directory.
client = EmobilityvmspocpiapisClient.from_environment(dotenv_path='/path/to/.env')
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuthorization (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)
* [`ocpiAuthorization (Custom Header Signature)`](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)

## List of APIs

* [CD Rs PULL](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/cd-rs-pull.md)
* [CD Rs PUSH](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/cd-rs-push.md)
* [Commands Callback](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/commands-callback.md)
* [Locations PULL](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/locations-pull.md)
* [Locations PUSH](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/locations-push.md)
* [Sessions PULL](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/sessions-pull.md)
* [Sessions PUSH](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/sessions-push.md)
* [Tariffs PULL](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/tariffs-pull.md)
* [Tariffs PUSH](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/tariffs-push.md)
* [Account](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/account.md)
* [Commands](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/controllers/commands.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/environment-based-client-initialization.md)

### HTTP

* [HttpResponse](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/http-response.md)
* [HttpRequest](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiHelper](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/api-helper.md)
* [HttpDateTime](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/http-date-time.md)
* [RFC3339DateTime](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/rfc3339-date-time.md)
* [UnixDateTime](https://www.github.com/sdks-io/vmsp-sdk-python-sdk/tree/1.0.0/doc/unix-date-time.md)

