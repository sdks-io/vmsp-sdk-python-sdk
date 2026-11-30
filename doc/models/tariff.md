
# Tariff

A Tariff object consists of a list of one or more Tariff Elements, which in turn consist of
Price Components. A Tariff Element is a group of Price Components that apply under the same
conditions. The rules for the conditions under which a Tariff Element applies are known as
its "restrictions". A Price Component describes how the usage of a particular dimension
(time, energy, etcetera) is mapped to an amount of money owed.

When the list of Tariff Elements contains more than one Element that has a Price Component
for a certain dimension, then the first Tariff Element with a Price Component for that
dimension in the list with matching Tariff Restrictions will be used.

To define a "Free of Charge" tariff in OCPI, a Tariff containing one Tariff Element with
no restrictions containing one Price Component with type = FLAT and price = 0.00 has to
be provided.

## Structure

`Tariff`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country_code` | `str` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Tariff.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `party_id` | `str` | Required | ID of the CPO that 'owns' this Tariff (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `id` | `str` | Required | Uniquely identifies the tariff within the CPO's platform (and suboperator platforms).<br><br>**Constraints**: *Maximum Length*: `64` |
| `currency` | `str` | Required | ISO-4217 code of the currency of this tariff.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `mtype` | [`TariffTypeEnum`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. |
| `tariff_alt_text` | [`List[DisplayText]`](../../doc/models/display-text.md) | Optional | List of multi-language alternative tariff info texts. |
| `tariff_alt_url` | `str` | Optional | URL to a web page that contains an explanation of the tariff information in human readable form. |
| `min_price` | [`PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. |
| `max_price` | [`PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. |
| `preauthorize_amount` | `float` | Optional | The amount that a Payment Terminal Provider should preauthorize when handling card<br>payment for a Session with this Tariff. |
| `tax_included` | [`TaxIncludedEnum`](../../doc/models/tax-included-enum.md) | Required | Indicates whether tax is included in the tariff price components. |
| `elements` | [`List[TariffElement]`](../../doc/models/tariff-element.md) | Required | List of Tariff Elements.<br><br>**Constraints**: *Minimum Items*: `1` |
| `start_date_time` | `datetime` | Optional | The time when this tariff becomes active, in UTC. time_zone field of the Location can<br>be used to convert to local time. Typically used for a new tariff that is already given<br>with the location, before it becomes active. |
| `end_date_time` | `datetime` | Optional | The time after which this tariff is no longer valid, in UTC. time_zone field of the<br>Location can be used to convert to local time. Typically used when this tariff is going<br>to be replaced with a different tariff in the near future. |
| `energy_mix` | [`EnergyMix`](../../doc/models/energy-mix.md) | Optional | This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff. |
| `last_updated` | `datetime` | Required | Timestamp when this Tariff was last updated (or created). |
| `shell_service_product_id` | `str` | Optional | Unique identifier for the service, which has a one-to-one relationship with the corresponding product identifier (shell_service_product_ID).<br><br>**Constraints**: *Maximum Length*: `100` |
| `shell_service_provider_name` | `str` | Optional | Name of the service provider, which has a one-to-one relationship with the corresponding product name (shell_service_provider_name).<br><br>**Constraints**: *Maximum Length*: `100` |
| `shell_service_name` | `str` | Optional | Name of the charging service, which has a one-to-one relationship with the corresponding product name (shell_service_name).<br><br>**Constraints**: *Maximum Length*: `100` |
| `legacy_type` | [`TariffTypeEnum`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. |
| `add_on_fee` | [`List[AddOnFee]`](../../doc/models/add-on-fee.md) | Optional | - |

## Example

```python
import dateutil.parser

from emobilityvmspocpiapis.models.display_text import DisplayText
from emobilityvmspocpiapis.models.price_component import PriceComponent
from emobilityvmspocpiapis.models.price_limit import PriceLimit
from emobilityvmspocpiapis.models.tariff import Tariff
from emobilityvmspocpiapis.models.tariff_dimension_type_enum import TariffDimensionTypeEnum
from emobilityvmspocpiapis.models.tariff_element import TariffElement
from emobilityvmspocpiapis.models.tariff_restrictions import TariffRestrictions
from emobilityvmspocpiapis.models.tariff_type_enum import TariffTypeEnum
from emobilityvmspocpiapis.models.tax_included_enum import TaxIncludedEnum

tariff = Tariff(
    country_code='country_code6',
    party_id='party_id8',
    id='id6',
    currency='currency6',
    tax_included=TaxIncludedEnum.YES,
    elements=[
        TariffElement(
            price_components=[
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
    mtype=TariffTypeEnum.PROFILE_CHEAP,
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
    tariff_alt_url='tariff_alt_url2',
    min_price=PriceLimit(
        before_taxes=101.04,
        after_taxes=247.66
    ),
    max_price=PriceLimit(
        before_taxes=63.46,
        after_taxes=210.08
    ),
    shell_service_product_id='ionna-premium',
    shell_service_provider_name='ChargingNetwork',
    shell_service_name='IONNA Premium'
)
```

