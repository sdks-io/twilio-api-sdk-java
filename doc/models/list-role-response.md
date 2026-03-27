
# List Role Response

*This model accepts additional fields of type Object.*

## Structure

`ListRoleResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Roles` | [`List<Role>`](../../doc/models/role.md) | Optional | - | List<Role> getRoles() | setRoles(List<Role> roles) |
| `Meta` | [`Meta`](../../doc/models/meta.md) | Optional | - | Meta getMeta() | setMeta(Meta meta) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "roles": [
    {
      "sid": "sid4",
      "account_sid": "account_sid8",
      "chat_service_sid": "chat_service_sid2",
      "friendly_name": "friendly_name8",
      "type": "conversation",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "sid": "sid4",
      "account_sid": "account_sid8",
      "chat_service_sid": "chat_service_sid2",
      "friendly_name": "friendly_name8",
      "type": "conversation",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "meta": {
    "first_page_url": "first_page_url0",
    "key": "key2",
    "next_page_url": "next_page_url4",
    "page": 240,
    "page_size": 56,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

