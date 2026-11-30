
# V3 Tariffs Response 1

## Structure

`V3TariffsResponse1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status_code` | `int` | Required | OCPI status code, 1000 for success. |
| `status_message` | `str` | Optional | An optional status message which may help when debugging. |
| `timestamp` | `datetime` | Required | The time this message was generated. |
| `data` | [`Tariff1`](../../doc/models/tariff-1.md) | Optional | Response data object or list of objects. |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.display_text import DisplayText
from emobilityvmspocpiapis.models.price_component import PriceComponent
from emobilityvmspocpiapis.models.price_limit import PriceLimit
from emobilityvmspocpiapis.models.tariff_1 import Tariff1
from emobilityvmspocpiapis.models.tariff_dimension_type_enum import TariffDimensionTypeEnum
from emobilityvmspocpiapis.models.tariff_element import TariffElement
from emobilityvmspocpiapis.models.tariff_restrictions import TariffRestrictions
from emobilityvmspocpiapis.models.tariff_type_enum import TariffTypeEnum
from emobilityvmspocpiapis.models.tax_included_enum import TaxIncludedEnum
from emobilityvmspocpiapis.models.v_3_tariffs_response_1 import V3TariffsResponse1

v_3_tariffs_response_1 = V3TariffsResponse1(
    status_code=1000,
    timestamp=dateutil.parser.parse('2016-03-13T12:52:32.123Z'),
    status_message='status_message4',
    data=Tariff1(
        country_code='country_code0',
        party_id='party_id2',
        id='id0',
        currency='currency0',
        tax_included=TaxIncludedEnum.YES,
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
            ),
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
            ),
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
        mtype=TariffTypeEnum.AD_HOC_PAYMENT,
        tariff_alt_text=[
            DisplayText(
                language='language6',
                text='text4'
            ),
            DisplayText(
                language='language6',
                text='text4'
            ),
            DisplayText(
                language='language6',
                text='text4'
            )
        ],
        tariff_alt_url='tariff_alt_url6',
        min_price=PriceLimit(
            before_taxes=101.04,
            after_taxes=247.66
        ),
        max_price=PriceLimit(
            before_taxes=63.46,
            after_taxes=210.08
        )
    )
)
```

