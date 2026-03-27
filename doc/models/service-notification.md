
# Service Notification

*This model accepts additional fields of type Object.*

## Structure

`ServiceNotification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this configuration.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ChatServiceSid` | `String` | Optional | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Configuration applies to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` | String getChatServiceSid() | setChatServiceSid(String chatServiceSid) |
| `NewMessage` | `Object` | Optional | The Push Notification configuration for New Messages. | Object getNewMessage() | setNewMessage(Object newMessage) |
| `AddedToConversation` | `Object` | Optional | The Push Notification configuration for being added to a Conversation. | Object getAddedToConversation() | setAddedToConversation(Object addedToConversation) |
| `RemovedFromConversation` | `Object` | Optional | The Push Notification configuration for being removed from a Conversation. | Object getRemovedFromConversation() | setRemovedFromConversation(Object removedFromConversation) |
| `LogEnabled` | `Boolean` | Optional | Weather the notification logging is enabled. | Boolean getLogEnabled() | setLogEnabled(Boolean logEnabled) |
| `Url` | `String` | Optional | An absolute API resource URL for this configuration. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid6",
  "chat_service_sid": "chat_service_sid0",
  "new_message": {
    "key1": "val1",
    "key2": "val2"
  },
  "added_to_conversation": {
    "key1": "val1",
    "key2": "val2"
  },
  "removed_from_conversation": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

