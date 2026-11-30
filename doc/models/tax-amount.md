
# Tax Amount

Tax information for a price component.

## Structure

`TaxAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `str` | Required | A description of the tax. In countries where a tax name is required like Canada this can be something like "QST". In countries where this is not required, this can be something more generic like "VAT" or "General Sales Tax". |
| `account_number` | `str` | Optional | Tax Account Number of the business entity remitting these taxes. Optional as this is not required in all countries. |
| `percentage` | `float` | Optional | Tax percentage. Optional as this is not required in all countries. |
| `amount` | `float` | Required | The amount of money of this tax that is due. |

## Example

```python
from emobilityvmspocpiapis.models.tax_amount import TaxAmount

tax_amount = TaxAmount(
    name='name6',
    amount=140.98,
    account_number='account_number6',
    percentage=201.94
)
```

