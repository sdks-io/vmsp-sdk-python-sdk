
# Product

List of subscription products associated with the user account.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `service_product_id` | `str` | Required | Unique identifier for the service product. |
| `service_name` | `str` | Required | Name of the service. |
| `service_provider_name` | `str` | Required | Name of the service provider. |
| `subscribed_on` | `datetime` | Required | Timestamp when the service was subscribed to. |
| `subscription_valid_upto` | `datetime` | Optional | Date until which the subscription is valid. |
| `subscription_next_payment` | `datetime` | Optional | Date of the next payment. |
| `subscription_fee` | `float` | Optional | Subscription fee amount. |
| `currency` | `str` | Optional | Currency code (ISO 4217). |
| `subscription_renewal_cadence` | [`SubscriptionRenewalCadenceEnum`](../../doc/models/subscription-renewal-cadence-enum.md) | Optional | Subscription renewal frequency. |
| `discount` | `float` | Required | Discount value associated with the product. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.product import Product
from emobilityvmspocpiapis.models.subscription_renewal_cadence_enum import SubscriptionRenewalCadenceEnum

product = Product(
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
```

