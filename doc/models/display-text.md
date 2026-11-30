
# Display Text

Multi-language text with a language code and text value.

## Structure

`DisplayText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `language` | `str` | Required | Language Code ISO 639-1.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `text` | `str` | Required | Text to be displayed to an end user. No markup, html etc. allowed.<br><br>**Constraints**: *Maximum Length*: `512` |

## Example

```python
from emobilityvmspocpiapis.models.display_text import DisplayText

display_text = DisplayText(
    language='language8',
    text='text6'
)
```

