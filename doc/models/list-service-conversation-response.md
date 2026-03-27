
# List Service Conversation Response

*This model accepts additional fields of type Object.*

## Structure

`ListServiceConversationResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Conversations` | [`List<ServiceConversation>`](../../doc/models/service-conversation.md) | Optional | - | List<ServiceConversation> getConversations() | setConversations(List<ServiceConversation> conversations) |
| `Meta` | [`Meta`](../../doc/models/meta.md) | Optional | - | Meta getMeta() | setMeta(Meta meta) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "conversations": [
    {
      "account_sid": "account_sid6",
      "chat_service_sid": "chat_service_sid0",
      "messaging_service_sid": "messaging_service_sid0",
      "sid": "sid2",
      "friendly_name": "friendly_name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_sid": "account_sid6",
      "chat_service_sid": "chat_service_sid0",
      "messaging_service_sid": "messaging_service_sid0",
      "sid": "sid2",
      "friendly_name": "friendly_name6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_sid": "account_sid6",
      "chat_service_sid": "chat_service_sid0",
      "messaging_service_sid": "messaging_service_sid0",
      "sid": "sid2",
      "friendly_name": "friendly_name6",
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

