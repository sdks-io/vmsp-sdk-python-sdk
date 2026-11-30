
# Signed Data

This class contains all the information of the signed data. Which encoding method is used,
if needed, the public key and a list of signed values.

## Structure

`SignedData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `encoding_method` | `str` | Required | The name of the encoding used in the SignedData field. This is the name given to the encoding by a company or group of companies.<br><br>**Constraints**: *Maximum Length*: `36` |
| `encoding_method_version` | `int` | Optional | Version of the EncodingMethod (when applicable). |
| `public_key` | `str` | Optional | Public key used to sign the data, base64 encoded.<br><br>**Constraints**: *Maximum Length*: `512` |
| `signed_values` | [`List[SignedValue]`](../../doc/models/signed-value.md) | Required | One or more signed values.<br><br>**Constraints**: *Minimum Items*: `1` |
| `url` | `str` | Optional | URL that can be shown to an EV driver. This URL gives the EV driver the possibility to check the signed data from a charging session.<br><br>**Constraints**: *Maximum Length*: `512` |

## Example

```python
from emobilityvmspocpiapis.models.signed_data import SignedData
from emobilityvmspocpiapis.models.signed_value import SignedValue

signed_data = SignedData(
    encoding_method='encoding_method8',
    signed_values=[
        SignedValue(
            nature='nature2',
            plain_data='plain_data4',
            signed_data='signed_data0'
        )
    ],
    encoding_method_version=174,
    public_key='public_key0',
    url='url0'
)
```

