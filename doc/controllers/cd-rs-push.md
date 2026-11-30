# CD Rs PUSH

```python
cd_rs_push_controller = client.cd_rs_push
```

## Class Name

`CDRsPUSHController`


# Receiver Post Cdr

Creates a new CDR. The POST method should contain the full and final CDR object.
CDRs cannot be changed or replaced once sent. Instead, a Credit CDR can be sent. Even though CDRs cannot change, it is possible that CDRs are delivered more than once.

```python
def receiver_post_cdr(self,
                     x_request_id,
                     x_correlation_id,
                     body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_request_id` | `str` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `x_correlation_id` | `str` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `body` | [`CDR`](../../doc/models/cdr.md) | Body, Required | The new CDR object. |

## Response Type

**201**: CDR successfully created. The Location header contains the URL to the newly created CDR.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```python
x_request_id = 'X-Request-ID2'

x_correlation_id = 'X-Correlation-ID2'

body = CDR(
    country_code='country_code6',
    party_id='party_id8',
    id='id6',
    start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    end_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    cdr_token=CdrToken(
        country_code='country_code8',
        party_id='party_id4',
        mtype=TokenTypeEnum.OTHER,
        contract_id='contract_id0'
    ),
    auth_method=AuthMethodEnum.WHITELIST,
    cdr_location=CdrLocation(
        id='id4',
        address='address0',
        city='city4',
        country='country8',
        coordinates=GeoLocation(
            latitude='50.770774',
            longitude='-126.104965'
        ),
        evse_uid='evse_uid2',
        evse_id='evse_id6',
        connector_id='connector_id0',
        connector_standard=ConnectorTypeEnum.DOMESTIC_E,
        connector_format=ConnectorFormatEnum.SOCKET,
        connector_power_type=PowerTypeEnum.AC_1_PHASE
    ),
    currency='currency6',
    charging_periods=[
        ChargingPeriod(
            start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            dimensions=[
                CdrDimension(
                    mtype=CdrDimensionTypeEnum.MAX_POWER,
                    volume=148.9
                )
            ]
        )
    ],
    total_cost=Price(
        before_taxes=40.94
    ),
    total_energy=208.56,
    total_time=184.48,
    last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
)

result = cd_rs_push_controller.receiver_post_cdr(
    x_request_id,
    x_correlation_id,
    body
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |

