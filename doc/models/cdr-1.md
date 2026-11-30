
# CDR 1

Response data object or list of objects.

## Structure

`CDR1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_code` | `str` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this CDR.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `party_id` | `str` | Required | ID of the CPO that 'owns' this CDR (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `str` | Required | Uniquely identifies the CDR.<br><br>**Constraints**: *Maximum Length*: `64` |
| `start_date_time` | `datetime` | Required | Start timestamp of the charging session, or in-case of a reservation (before the start of a session) the start of the reservation. |
| `end_date_time` | `datetime` | Required | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. |
| `session_id` | `str` | Optional | Unique ID of the Session for which this CDR is sent. Is only allowed to be omitted when the CPO has not implemented the Sessions module or this CDR is the result of a reservation that never became a charging session.<br><br>**Constraints**: *Maximum Length*: `36` |
| `booking_id` | `str` | Optional | Unique ID of the Booking for which this CDR can also be sent. Is only allowed to be omitted when the Session was reserved.<br><br>**Constraints**: *Maximum Length*: `36` |
| `cdr_token` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. |
| `auth_method` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. |
| `authorization_reference` | `str` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` |
| `cdr_location` | [`CdrLocation`](../../doc/models/cdr-location.md) | Required | The CdrLocation class contains only the relevant information from the Location object<br>that is needed in a CDR. |
| `meter_id` | `str` | Optional | Identification of the Meter inside the Charge Point.<br><br>**Constraints**: *Maximum Length*: `255` |
| `currency` | `str` | Required | Currency of the CDR in ISO 4217 Code.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `tariffs` | [`List[Tariff]`](../../doc/models/tariff.md) | Optional | List of relevant Tariffs, see the Tariffs module. When relevant, a "Free of Charge"<br>tariff should also be in this list, and point to a defined "Free of Charge" Tariff. |
| `charging_periods` | [`List[ChargingPeriod]`](../../doc/models/charging-period.md) | Required | List of Charging Periods that make up this charging session.<br><br>**Constraints**: *Minimum Items*: `1` |
| `signed_data` | [`SignedData`](../../doc/models/signed-data.md) | Optional | This class contains all the information of the signed data. Which encoding method is used,<br>if needed, the public key and a list of signed values. |
| `total_cost` | [`Price`](../../doc/models/price.md) | Required | Price information with tax details. |
| `total_fixed_cost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `total_energy` | `float` | Required | Total energy charged, in kWh. |
| `total_energy_cost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `total_time` | `float` | Required | Total duration of the charging session (including the duration of charging and not charging), in hours. |
| `total_time_cost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `total_parking_time` | `float` | Optional | Total duration of the charging session where the EV was not charging (no energy was transferred between EVSE and EV), in hours. |
| `total_parking_cost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `total_reservation_cost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `remark` | `str` | Optional | Optional remark, can be used to provide additional human readable information to the CDR, for example reason why a transaction was stopped.<br><br>**Constraints**: *Maximum Length*: `255` |
| `add_on_fee` | [`List[AddOnFee]`](../../doc/models/add-on-fee.md) | Optional | - |
| `invoice_reference_id` | `str` | Optional | This field can be used to reference an invoice, that will later be sent for this CDR. Making it easier to link a CDR to a given invoice. Maybe even group CDRs that will be on the same invoice.<br><br>**Constraints**: *Maximum Length*: `39` |
| `credit` | `bool` | Optional | When set to true, this is a Credit CDR, and the field credit_reference_id needs to be set as well. |
| `credit_reference_id` | `str` | Optional | Is required to be set for a Credit CDR. This SHALL contain the id of the CDR for which this is a Credit CDR.<br><br>**Constraints**: *Maximum Length*: `39` |
| `home_charging_compensation` | `bool` | Optional | When set to true, this CDR is for a charging session using the home charger of the EV Driver for which the energy cost needs to be financially compensated to the EV Driver. |
| `last_updated` | `datetime` | Required | Timestamp when this CDR was last updated (or created). |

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

cdr_1 = CDR1(
    country_code='country_code6',
    party_id='party_id6',
    id='id4',
    start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    end_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    cdr_token=CdrToken(
        country_code='country_code8',
        party_id='party_id4',
        mtype=TokenTypeEnum.OTHER,
        contract_id='contract_id0'
    ),
    auth_method=AuthMethodEnum.COMMAND,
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
        connector_power_type=PowerTypeEnum.AC_1_PHASE,
        name='name4',
        postal_code='postal_code6',
        state='state0'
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
    total_energy=151.14,
    total_time=127.06,
    last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    session_id='session_id4',
    booking_id='booking_id8',
    authorization_reference='authorization_reference4',
    meter_id='meter_id4',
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
        )
    ]
)
```

