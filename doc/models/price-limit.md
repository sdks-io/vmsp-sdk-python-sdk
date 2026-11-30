
# Price Limit

Price limit with before and after taxes values.

## Structure

`PriceLimit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `before_taxes` | `float` | Required | Price/Cost excluding taxes. |
| `after_taxes` | `float` | Optional | Price/Cost including taxes. |

## Example

```python
from emobilityvmspocpiapis.models.price_limit import PriceLimit

price_limit = PriceLimit(
    before_taxes=2.16,
    after_taxes=148.78
)
```

