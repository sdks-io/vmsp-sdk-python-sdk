
# Signed Value

This class contains the signed and the plain/unsigned data.
By decoding the data, the receiver can check if the content has not been altered.

## Structure

`SignedValue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `nature` | `str` | Required | Nature of the value, in other words, the event this value belongs to.<br>Possible values: Start (value at the start of the Session), End (signed value at<br>the end of the Session), Intermediate (signed values taken during the Session).<br><br>**Constraints**: *Maximum Length*: `32` |
| `plain_data` | `str` | Required | The un-encoded string of data. The format of the content depends on the EncodingMethod field.<br><br>**Constraints**: *Maximum Length*: `512` |
| `signed_data` | `str` | Required | Blob of signed data, base64 encoded. The format of the content depends on the EncodingMethod field.<br><br>**Constraints**: *Maximum Length*: `5000` |

## Example

```python
from emobilityvmspocpiapis.models.signed_value import SignedValue

signed_value = SignedValue(
    nature='nature8',
    plain_data='plain_data0',
    signed_data='signed_data6'
)
```

