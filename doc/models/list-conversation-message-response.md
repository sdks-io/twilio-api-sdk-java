
# List Conversation Message Response

*This model accepts additional fields of type Object.*

## Structure

`ListConversationMessageResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Messages` | [`List<ConversationMessage>`](../../doc/models/conversation-message.md) | Optional | - | List<ConversationMessage> getMessages() | setMessages(List<ConversationMessage> messages) |
| `Meta` | [`Meta`](../../doc/models/meta.md) | Optional | - | Meta getMeta() | setMeta(Meta meta) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "messages": [
    {
      "account_sid": "account_sid4",
      "conversation_sid": "conversation_sid4",
      "sid": "sid0",
      "index": 144,
      "author": "author8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_sid": "account_sid4",
      "conversation_sid": "conversation_sid4",
      "sid": "sid0",
      "index": 144,
      "author": "author8",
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

