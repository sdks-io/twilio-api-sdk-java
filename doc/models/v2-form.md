
# V2 Form

*This model accepts additional fields of type Object.*

## Structure

`V2Form`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FormType` | [`FormEnumFormTypes`](../../doc/models/form-enum-form-types.md) | Optional | The Type of this Form. Currently only `form-push` is supported. | FormEnumFormTypes getFormType() | setFormType(FormEnumFormTypes formType) |
| `Forms` | `Object` | Optional | Object that contains the available forms for this type. This available forms are given in the standard [JSON Schema](https://json-schema.org/) format | Object getForms() | setForms(Object forms) |
| `FormMeta` | `Object` | Optional | Additional information for the available forms for this type. E.g. The separator string used for `binding` in a Factor push. | Object getFormMeta() | setFormMeta(Object formMeta) |
| `Url` | `String` | Optional | The URL to access the forms for this type. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "form_type": "form-push",
  "forms": {
    "key1": "val1",
    "key2": "val2"
  },
  "form_meta": {
    "key1": "val1",
    "key2": "val2"
  },
  "url": "url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

