# Tariffs PUSH

```python
tariffs_push_controller = client.tariffs_push
```

## Class Name

`TariffsPUSHController`


# Receiver Put Tariff

Push new or updated Tariff object to the eMSP.

```python
def receiver_put_tariff(self,
                       x_request_id,
                       x_correlation_id,
                       country_code,
                       party_id,
                       tariff_id,
                       body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_request_id` | `str` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `x_correlation_id` | `str` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `country_code` | `str` | Template, Required | Country code of the CPO that 'owns' this object (ISO-3166 alpha-2).<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `party_id` | `str` | Template, Required | Party ID (Provider ID) of the CPO that 'owns' this object (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `tariff_id` | `str` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Tariff`](../../doc/models/tariff.md) | Body, Required | New or updated Tariff object. |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```python
x_request_id = 'X-Request-ID2'

x_correlation_id = 'X-Correlation-ID2'

country_code = 'country_code0'

party_id = 'party_id2'

tariff_id = 'tariff_id0'

body = Tariff(
    country_code='country_code6',
    party_id='party_id8',
    id='id6',
    currency='currency6',
    tax_included=TaxIncludedEnum.YES,
    elements=[
        TariffElement(
            price_components=[
                PriceComponent(
                    mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                    price=107.9,
                    step_size=52
                )
            ]
        )
    ],
    last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    shell_service_product_id='ionna-premium',
    shell_service_provider_name='ChargingNetwork',
    shell_service_name='IONNA Premium'
)

result = tariffs_push_controller.receiver_put_tariff(
    x_request_id,
    x_correlation_id,
    country_code,
    party_id,
    tariff_id,
    body
)
print(result)
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |

