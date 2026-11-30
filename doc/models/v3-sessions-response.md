
# V3 Sessions Response

## Structure

`V3SessionsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`List[Session]`](../../doc/models/session.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.add_on_fee import AddOnFee
from emobilityvmspocpiapis.models.add_on_fee_type_enum import AddOnFeeTypeEnum
from emobilityvmspocpiapis.models.auth_method_enum import AuthMethodEnum
from emobilityvmspocpiapis.models.cdr_dimension import CdrDimension
from emobilityvmspocpiapis.models.cdr_dimension_type_enum import CdrDimensionTypeEnum
from emobilityvmspocpiapis.models.cdr_token import CdrToken
from emobilityvmspocpiapis.models.charge_type_enum import ChargeTypeEnum
from emobilityvmspocpiapis.models.charging_period import ChargingPeriod
from emobilityvmspocpiapis.models.session import Session
from emobilityvmspocpiapis.models.session_status_enum import SessionStatusEnum
from emobilityvmspocpiapis.models.token_type_enum import TokenTypeEnum
from emobilityvmspocpiapis.models.v_3_sessions_response import V3SessionsResponse

v_3_sessions_response = V3SessionsResponse(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message2',
    data=[
        Session(
            country_code='country_code0',
            party_id='party_id2',
            id='id0',
            start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            kwh=82.52,
            cdr_token=CdrToken(
                country_code='country_code8',
                party_id='party_id4',
                mtype=TokenTypeEnum.OTHER,
                contract_id='contract_id0'
            ),
            auth_method=AuthMethodEnum.WHITELIST,
            location_id='location_id4',
            evse_uid='evse_uid4',
            currency='currency0',
            status=SessionStatusEnum.IDLING,
            last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            end_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            authorization_reference='authorization_reference0',
            add_on_fee=[
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                ),
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                ),
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                )
            ],
            connector_id='connector_id6',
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
            ]
        ),
        Session(
            country_code='country_code0',
            party_id='party_id2',
            id='id0',
            start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            kwh=82.52,
            cdr_token=CdrToken(
                country_code='country_code8',
                party_id='party_id4',
                mtype=TokenTypeEnum.OTHER,
                contract_id='contract_id0'
            ),
            auth_method=AuthMethodEnum.WHITELIST,
            location_id='location_id4',
            evse_uid='evse_uid4',
            currency='currency0',
            status=SessionStatusEnum.IDLING,
            last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            end_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            authorization_reference='authorization_reference0',
            add_on_fee=[
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                ),
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                ),
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                )
            ],
            connector_id='connector_id6',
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
            ]
        ),
        Session(
            country_code='country_code0',
            party_id='party_id2',
            id='id0',
            start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            kwh=82.52,
            cdr_token=CdrToken(
                country_code='country_code8',
                party_id='party_id4',
                mtype=TokenTypeEnum.OTHER,
                contract_id='contract_id0'
            ),
            auth_method=AuthMethodEnum.WHITELIST,
            location_id='location_id4',
            evse_uid='evse_uid4',
            currency='currency0',
            status=SessionStatusEnum.IDLING,
            last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            end_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
            authorization_reference='authorization_reference0',
            add_on_fee=[
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                ),
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                ),
                AddOnFee(
                    name=ChargeTypeEnum.TAX,
                    description='description6',
                    amount=251.98,
                    fee_charged=35.08,
                    mtype=AddOnFeeTypeEnum.HOURLY
                )
            ],
            connector_id='connector_id6',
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
            ]
        )
    ]
)
```

