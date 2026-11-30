
# Account Response

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`AccountDetails2`](../../doc/models/account-details-2.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.account_details_2 import AccountDetails2
from emobilityvmspocpiapis.models.account_response import AccountResponse
from emobilityvmspocpiapis.models.account_state_enum import AccountStateEnum
from emobilityvmspocpiapis.models.account_state_reason_enum import AccountStateReasonEnum
from emobilityvmspocpiapis.models.benefit import Benefit
from emobilityvmspocpiapis.models.emaid import Emaid
from emobilityvmspocpiapis.models.product import Product
from emobilityvmspocpiapis.models.status_2_enum import Status2Enum
from emobilityvmspocpiapis.models.subscription_renewal_cadence_enum import SubscriptionRenewalCadenceEnum
from emobilityvmspocpiapis.models.type_of_emaid_enum import TypeOfEmaidEnum

account_response = AccountResponse(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message6',
    data=AccountDetails2(
        account_id='account_id2',
        account_state=AccountStateEnum.PENDING,
        products=[
            Product(
                service_product_id='service_product_id4',
                service_name='service_name8',
                service_provider_name='service_provider_name0',
                subscribed_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                discount=166.88,
                subscription_valid_upto=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                subscription_next_payment=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                subscription_fee=35.3,
                currency='currency8',
                subscription_renewal_cadence=SubscriptionRenewalCadenceEnum.QUARTERLY
            )
        ],
        created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
        account_state_reason=AccountStateReasonEnum.USER_PENDING_DELETION,
        benefits=[
            Benefit(
                benefit_id='benefit_id6',
                name='name4',
                priority=128,
                activated_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                expires_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                currency='currency4',
                cpos_included=[
                    'cpos_included8',
                    'cpos_included9'
                ],
                cpos_excluded=[
                    'cpos_excluded2',
                    'cpos_excluded1',
                    'cpos_excluded0'
                ],
                initial_value=115.72,
                remaining_value=51.92
            ),
            Benefit(
                benefit_id='benefit_id6',
                name='name4',
                priority=128,
                activated_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                expires_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                currency='currency4',
                cpos_included=[
                    'cpos_included8',
                    'cpos_included9'
                ],
                cpos_excluded=[
                    'cpos_excluded2',
                    'cpos_excluded1',
                    'cpos_excluded0'
                ],
                initial_value=115.72,
                remaining_value=51.92
            ),
            Benefit(
                benefit_id='benefit_id6',
                name='name4',
                priority=128,
                activated_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                expires_on=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                currency='currency4',
                cpos_included=[
                    'cpos_included8',
                    'cpos_included9'
                ],
                cpos_excluded=[
                    'cpos_excluded2',
                    'cpos_excluded1',
                    'cpos_excluded0'
                ],
                initial_value=115.72,
                remaining_value=51.92
            )
        ],
        emaids=[
            Emaid(
                emaid='emaid0',
                type_of_emaid=TypeOfEmaidEnum.APP,
                status=Status2Enum.ACTIVE,
                vin='vin4',
                pcid='pcid8',
                pki_contract_start_date=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
                pki_contract_end_date=dateutil.parser.parse('2016-03-13T12:52:32.123Z')
            )
        ]
    )
)
```

