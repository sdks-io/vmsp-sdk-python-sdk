
# V3 Cdrs Response 1

## Structure

`V3CdrsResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`CDR1`](../../doc/models/cdr-1.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.auth_method_enum import AuthMethodEnum
from emobilityvmspocpiapis.models.cdr_1 import CDR1
from emobilityvmspocpiapis.models.cdr_dimension import CdrDimension
from emobilityvmspocpiapis.models.cdr_dimension_type_enum import CdrDimensionTypeEnum
from emobilityvmspocpiapis.models.cdr_location import CdrLocation
from emobilityvmspocpiapis.models.cdr_token import CdrToken
from emobilityvmspocpiapis.models.charging_period import ChargingPeriod
from emobilityvmspocpiapis.models.connector_format_enum import ConnectorFormatEnum
from emobilityvmspocpiapis.models.connector_type_enum import ConnectorTypeEnum
from emobilityvmspocpiapis.models.display_text import DisplayText
from emobilityvmspocpiapis.models.geo_location import GeoLocation
from emobilityvmspocpiapis.models.power_type_enum import PowerTypeEnum
from emobilityvmspocpiapis.models.price import Price
from emobilityvmspocpiapis.models.price_component import PriceComponent
from emobilityvmspocpiapis.models.price_limit import PriceLimit
from emobilityvmspocpiapis.models.tariff import Tariff
from emobilityvmspocpiapis.models.tariff_dimension_type_enum import TariffDimensionTypeEnum
from emobilityvmspocpiapis.models.tariff_element import TariffElement
from emobilityvmspocpiapis.models.tariff_restrictions import TariffRestrictions
from emobilityvmspocpiapis.models.tariff_type_enum import TariffTypeEnum
from emobilityvmspocpiapis.models.tax_amount import TaxAmount
from emobilityvmspocpiapis.models.tax_included_enum import TaxIncludedEnum
from emobilityvmspocpiapis.models.token_type_enum import TokenTypeEnum
from emobilityvmspocpiapis.models.v_3_cdrs_response_1 import V3CdrsResponse1

v_3_cdrs_response_1 = V3CdrsResponse1(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message6',
    data=CDR1(
        country_code='country_code0',
        party_id='party_id2',
        id='id0',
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
                latitude='latitude4',
                longitude='longitude4'
            ),
            evse_uid='evse_uid2',
            evse_id='evse_id6',
            connector_id='connector_id0',
            connector_standard=ConnectorTypeEnum.DOMESTIC_E,
            connector_format=ConnectorFormatEnum.SOCKET,
            connector_power_type=PowerTypeEnum.AC_1_PHASE,
            name='name4',
            postal_code='postal_code6',
            state='state0'
        ),
        currency='currency0',
        charging_periods=[
            ChargingPeriod(
                start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                dimensions=[
                    CdrDimension(
                        mtype=CdrDimensionTypeEnum.MAX_POWER,
                        volume=148.9
                    ),
                    CdrDimension(
                        mtype=CdrDimensionTypeEnum.MAX_POWER,
                        volume=148.9
                    )
                ],
                tariff_id='tariff_id2'
            ),
            ChargingPeriod(
                start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                dimensions=[
                    CdrDimension(
                        mtype=CdrDimensionTypeEnum.MAX_POWER,
                        volume=148.9
                    ),
                    CdrDimension(
                        mtype=CdrDimensionTypeEnum.MAX_POWER,
                        volume=148.9
                    )
                ],
                tariff_id='tariff_id2'
            ),
            ChargingPeriod(
                start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                dimensions=[
                    CdrDimension(
                        mtype=CdrDimensionTypeEnum.MAX_POWER,
                        volume=148.9
                    ),
                    CdrDimension(
                        mtype=CdrDimensionTypeEnum.MAX_POWER,
                        volume=148.9
                    )
                ],
                tariff_id='tariff_id2'
            )
        ],
        total_cost=Price(
            before_taxes=40.94,
            taxes=[
                TaxAmount(
                    name='name0',
                    amount=37.12,
                    account_number='account_number0',
                    percentage=98.08
                )
            ]
        ),
        total_energy=172.9,
        total_time=148.82,
        last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        session_id='session_id2',
        booking_id='booking_id4',
        authorization_reference='authorization_reference0',
        meter_id='meter_id2',
        tariffs=[
            Tariff(
                country_code='country_code8',
                party_id='party_id0',
                id='id8',
                currency='currency8',
                tax_included=TaxIncludedEnum.NO,
                elements=[
                    TariffElement(
                        price_components=[
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            ),
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            ),
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            )
                        ],
                        restrictions=TariffRestrictions(
                            start_time='start_time2',
                            end_time='end_time6',
                            start_date='start_date2',
                            end_date='end_date4',
                            min_kwh=49.54
                        )
                    )
                ],
                last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                mtype=TariffTypeEnum.PROFILE_FAST,
                tariff_alt_text=[
                    DisplayText(
                        language='language6',
                        text='text4'
                    )
                ],
                tariff_alt_url='tariff_alt_url4',
                min_price=PriceLimit(
                    before_taxes=101.04,
                    after_taxes=247.66
                ),
                max_price=PriceLimit(
                    before_taxes=63.46,
                    after_taxes=210.08
                )
            ),
            Tariff(
                country_code='country_code8',
                party_id='party_id0',
                id='id8',
                currency='currency8',
                tax_included=TaxIncludedEnum.NO,
                elements=[
                    TariffElement(
                        price_components=[
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            ),
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            ),
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            )
                        ],
                        restrictions=TariffRestrictions(
                            start_time='start_time2',
                            end_time='end_time6',
                            start_date='start_date2',
                            end_date='end_date4',
                            min_kwh=49.54
                        )
                    )
                ],
                last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                mtype=TariffTypeEnum.PROFILE_FAST,
                tariff_alt_text=[
                    DisplayText(
                        language='language6',
                        text='text4'
                    )
                ],
                tariff_alt_url='tariff_alt_url4',
                min_price=PriceLimit(
                    before_taxes=101.04,
                    after_taxes=247.66
                ),
                max_price=PriceLimit(
                    before_taxes=63.46,
                    after_taxes=210.08
                )
            ),
            Tariff(
                country_code='country_code8',
                party_id='party_id0',
                id='id8',
                currency='currency8',
                tax_included=TaxIncludedEnum.NO,
                elements=[
                    TariffElement(
                        price_components=[
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            ),
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            ),
                            PriceComponent(
                                mtype=TariffDimensionTypeEnum.CONGESTION_TIME,
                                price=107.9,
                                step_size=52,
                                vat=186.46
                            )
                        ],
                        restrictions=TariffRestrictions(
                            start_time='start_time2',
                            end_time='end_time6',
                            start_date='start_date2',
                            end_date='end_date4',
                            min_kwh=49.54
                        )
                    )
                ],
                last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                mtype=TariffTypeEnum.PROFILE_FAST,
                tariff_alt_text=[
                    DisplayText(
                        language='language6',
                        text='text4'
                    )
                ],
                tariff_alt_url='tariff_alt_url4',
                min_price=PriceLimit(
                    before_taxes=101.04,
                    after_taxes=247.66
                ),
                max_price=PriceLimit(
                    before_taxes=63.46,
                    after_taxes=210.08
                )
            )
        ]
    )
)
```

