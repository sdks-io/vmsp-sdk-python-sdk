
# Custom Header Signature



Documentation for accessing and setting credentials for ocpiAuthorization.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| Authorization | `str` | A fixed token header. Format `Token <token_value>`. | `authorization` |



**Note:** Auth credentials can be set using `OcpiAuthorizationCredentials` object, passed in as named parameter `ocpi_authorization_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from emobilityvmspocpiapis.emobilityvmspocpiapis_client import EmobilityvmspocpiapisClient
from emobilityvmspocpiapis.http.auth.ocpi_authorization import OcpiAuthorizationCredentials

client = EmobilityvmspocpiapisClient(
    ocpi_authorization_credentials=OcpiAuthorizationCredentials(
        authorization='Authorization'
    )
)
```


