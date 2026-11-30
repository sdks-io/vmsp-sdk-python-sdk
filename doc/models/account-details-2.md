
# Account Details 2

Response data object or list of objects.

## Structure

`AccountDetails2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `str` | Required | Unique identifier for the account |
| `account_state` | [`AccountStateEnum`](../../doc/models/account-state-enum.md) | Required | Current state of the account:<br><br>* PENDING: user data stored at Shell (after accepting Shell terms → also trigger account linking with GCDM), but account creation flow not finished (e.g. payment setup not completed) → on new webscreens link out, redirect customer directly to pending account creation step<br>* ACTIVE: user creation fully finished, e.g. also payment method added<br>* BLOCKED: user account blocked due to terms updated, pending deletion, payment invalid (CC deleted or expired) |
| `account_state_reason` | [`AccountStateReasonEnum`](../../doc/models/account-state-reason-enum.md) | Optional | Reason for the current account state:<br><br>* UNKNOWN: Used for unknown reasons when account_state is BLOCKED - Maps to status_code 2904<br>* USER_PENDING_DELETION: Oauth2OemUserDetails.pendingDeletion is true - user pending deletion - Maps to status_code 2900<br>* USER_TERMS_NOT_ACCEPTED: User has not accepted terms and conditions - Maps to status_code 2903<br>* PAYMENT_METHOD_NOT_SET_UP: Payment method not configured in payment system - Maps to status_code 2906<br>* PAYMENT_METHOD_CARD_EXPIRED: Payment card has expired - Maps to status_code 2907<br>* EMAID_NOT_CREATED: EMAID not created - Maps to status_code 2908<br>* PAYMENT_FAILED: Account in blocked state due to payment collection failure - Maps to status_code 2910<br><br>The field is undefined: No specific reason (returned with status_code 1000 when account_state is ACTIVE, or 2902 when PENDING) |
| `products` | [`List[Product]`](../../doc/models/product.md) | Required | - |
| `benefits` | [`List[Benefit]`](../../doc/models/benefit.md) | Optional | - |
| `emaids` | [`List[Emaid]`](../../doc/models/emaid.md) | Optional | - |
| `created_at` | `datetime` | Required | Timestamp when the account was created. |
| `updated_at` | `datetime` | Required | Timestamp when the account was last updated. In initial account creation, same as created_at. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.account_details_2 import AccountDetails2
from emobilityvmspocpiapis.models.account_state_enum import AccountStateEnum
from emobilityvmspocpiapis.models.account_state_reason_enum import AccountStateReasonEnum
from emobilityvmspocpiapis.models.benefit import Benefit
from emobilityvmspocpiapis.models.emaid import Emaid
from emobilityvmspocpiapis.models.product import Product
from emobilityvmspocpiapis.models.status_2_enum import Status2Enum
from emobilityvmspocpiapis.models.subscription_renewal_cadence_enum import SubscriptionRenewalCadenceEnum
from emobilityvmspocpiapis.models.type_of_emaid_enum import TypeOfEmaidEnum

account_details_2 = AccountDetails2(
    account_id='account_id8',
    account_state=AccountStateEnum.ACTIVE,
    products=[
        Product(
            service_product_id='ionna-premium',
            service_name='IONNA Premium',
            service_provider_name='ChargingNetwork',
            subscribed_on=dateutil.parser.parse('2026-01-01T00:00:00Z'),
            discount=10,
            subscription_valid_upto=dateutil.parser.parse('2026-12-31T00:00:00Z'),
            subscription_next_payment=dateutil.parser.parse('2026-12-31T00:00:00Z'),
            subscription_fee=50,
            currency='USD',
            subscription_renewal_cadence=SubscriptionRenewalCadenceEnum.NO_RENEWAL
        )
    ],
    created_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    updated_at=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    account_state_reason=AccountStateReasonEnum.EMAID_NOT_CREATED,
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
        ),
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
```

