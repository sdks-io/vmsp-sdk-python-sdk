
# Session

The Session object describes one charging session. That doesn't mean it is required that energy
has been transferred between EV and the Charge Point. It is possible that the EV never took
energy from the Charge Point because it was instructed not to take energy by the driver.
But as the EV was connected to the Charge Point, some form of start tariff, park tariff or
reservation cost might be relevant.

## Structure

`Session`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_code` | `str` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Session.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `party_id` | `str` | Required | ID of the CPO that 'owns' this Session (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `str` | Required | The unique id that identifies the charging session in the CPO platform.<br><br>**Constraints**: *Maximum Length*: `36` |
| `start_date_time` | `datetime` | Required | The timestamp when the session became ACTIVE in the Charge Point.<br>When the session is still PENDING, this field SHALL be set to the time the Session was<br>created at the Charge Point. When a Session goes from PENDING to ACTIVE, this field SHALL<br>be updated to the moment the Session went to ACTIVE in the Charge Point. |
| `end_date_time` | `datetime` | Optional | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. |
| `kwh` | `float` | Required | How many kWh were charged. |
| `cdr_token` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. |
| `auth_method` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. |
| `authorization_reference` | `str` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` |
| `add_on_fee` | [`List[AddOnFee]`](../../doc/models/add-on-fee.md) | Optional | - |
| `location_id` | `str` | Required | Location.id of the Location object of this CPO, on which the charging session is/was happening.<br><br>**Constraints**: *Maximum Length*: `64` |
| `evse_uid` | `str` | Required | EVSE.uid of the EVSE of this Location on which the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no EVSE yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` |
| `connector_id` | `str` | Optional | Connector.id of the Connector of this Location where the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no connector yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` |
| `currency` | `str` | Required | ISO 4217 code of the currency used for this session.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `charging_periods` | [`List[ChargingPeriod]`](../../doc/models/charging-period.md) | Optional | An optional list of Charging Periods that can be used to calculate and verify the total cost. |
| `total_cost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. |
| `status` | [`SessionStatusEnum`](../../doc/models/session-status-enum.md) | Required | Defines the state of a session. |
| `last_updated` | `datetime` | Required | Timestamp when this Session was last updated (or created). |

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

session = Session(
    country_code='country_code8',
    party_id='party_id0',
    id='id8',
    start_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    kwh=59.2,
    cdr_token=CdrToken(
        country_code='country_code8',
        party_id='party_id4',
        mtype=TokenTypeEnum.OTHER,
        contract_id='contract_id0'
    ),
    auth_method=AuthMethodEnum.COMMAND,
    location_id='location_id2',
    evse_uid='evse_uid8',
    currency='currency8',
    status=SessionStatusEnum.IDLING,
    last_updated=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    end_date_time=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    authorization_reference='authorization_reference8',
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
        )
    ],
    connector_id='connector_id4',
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
        )
    ]
)
```

