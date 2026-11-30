
# Price

Price information with tax details.

## Structure

`Price`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `before_taxes` | `float` | Required | Price/Cost excluding taxes. |
| `taxes` | [`List[TaxAmount]`](../../doc/models/tax-amount.md) | Optional | All taxes that are applicable to this price and relevant to the receiver of the Session or CDR. |

## Example

```python
from emobilityvmspocpiapis.models.price import Price
from emobilityvmspocpiapis.models.tax_amount import TaxAmount

price = Price(
    before_taxes=183.82,
    taxes=[
        TaxAmount(
            name='name0',
            amount=37.12,
            account_number='account_number0',
            percentage=98.08
        ),
        TaxAmount(
            name='name0',
            amount=37.12,
            account_number='account_number0',
            percentage=98.08
        )
    ]
)
```

