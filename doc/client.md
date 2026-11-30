
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `"api-test.shell.com/na/ev"` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| http_client_instance | `Union[Session, HttpClientProvider]` | The Http Client passed from the sdk user for making requests |
| override_http_client_configuration | `bool` | The value which determines to override properties of the passed Http Client from the sdk user |
| http_call_back | `HttpCallBack` | The callback value that is invoked before and after an HTTP call is made to an endpoint |
| timeout | `float` | The value to use for connection timeout. <br> **Default: 60** |
| max_retries | `int` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| backoff_factor | `float` | A backoff factor to apply between attempts after the second try. <br> **Default: 2** |
| retry_statuses | `Array of int` | The http statuses on which retry is to be done. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array of string` | The http methods on which retry is to be done. <br> **Default: ["GET", "PUT"]** |
| proxy_settings | [`ProxySettings`](../doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| bearer_authorization_credentials | [`BearerAuthorizationCredentials`](auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |
| ocpi_authorization_credentials | [`OcpiAuthorizationCredentials`](auth/custom-header-signature.md) | The credential object for Custom Header Signature |

The API client can be initialized as follows:

## Code-Based Client Initialization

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

## Environment-Based Client Initialization

```python
from emobilityvmspocpiapis.emobilityvmspocpiapis_client import EmobilityvmspocpiapisClient

# Specify the path to your .env file if it’s located outside the project’s root directory.
client = EmobilityvmspocpiapisClient.from_environment(dotenv_path='/path/to/.env')
```

See the [Environment-Based Client Initialization](../doc/environment-based-client-initialization.md) section for details.

## eMobility VMSP OCPI APIs Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| account | Gets AccountController |
| cd_rs_pull | Gets CDRsPULLController |
| cd_rs_push | Gets CDRsPUSHController |
| commands | Gets CommandsController |
| commands_callback | Gets CommandsCallbackController |
| locations_pull | Gets LocationsPULLController |
| locations_push | Gets LocationsPUSHController |
| sessions_pull | Gets SessionsPULLController |
| sessions_push | Gets SessionsPUSHController |
| tariffs_pull | Gets TariffsPULLController |
| tariffs_push | Gets TariffsPUSHController |

