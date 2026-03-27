
# Service User Conversation

*This model accepts additional fields of type Object.*

## Structure

`ServiceUserConversation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ChatServiceSid` | `String` | Optional | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` | String getChatServiceSid() | setChatServiceSid(String chatServiceSid) |
| `ConversationSid` | `String` | Optional | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this User Conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CH[0-9a-fA-F]{32}$` | String getConversationSid() | setConversationSid(String conversationSid) |
| `UnreadMessagesCount` | `Integer` | Optional | The number of unread Messages in the Conversation for the Participant. | Integer getUnreadMessagesCount() | setUnreadMessagesCount(Integer unreadMessagesCount) |
| `LastReadMessageIndex` | `Integer` | Optional | The index of the last Message in the Conversation that the Participant has read. | Integer getLastReadMessageIndex() | setLastReadMessageIndex(Integer lastReadMessageIndex) |
| `ParticipantSid` | `String` | Optional | The unique ID of the [participant](https://www.twilio.com/docs/conversations/api/conversation-participant-resource) the user conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MB[0-9a-fA-F]{32}$` | String getParticipantSid() | setParticipantSid(String participantSid) |
| `UserSid` | `String` | Optional | The unique string that identifies the [User resource](https://www.twilio.com/docs/conversations/api/user-resource).<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^US[0-9a-fA-F]{32}$` | String getUserSid() | setUserSid(String userSid) |
| `FriendlyName` | `String` | Optional | The human-readable name of this conversation, limited to 256 characters. Optional. | String getFriendlyName() | setFriendlyName(String friendlyName) |
| `ConversationState` | [`ServiceUserConversationState`](../../doc/models/service-user-conversation-state.md) | Optional | The current state of this User Conversation. One of `inactive`, `active` or `closed`. | ServiceUserConversationState getConversationState() | setConversationState(ServiceUserConversationState conversationState) |
| `Timers` | `Object` | Optional | Timer date values representing state update for this conversation. | Object getTimers() | setTimers(Object timers) |
| `Attributes` | `String` | Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. | String getAttributes() | setAttributes(String attributes) |
| `DateCreated` | `LocalDateTime` | Optional | The date that this conversation was created, given in ISO 8601 format. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date that this conversation was last updated, given in ISO 8601 format. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `CreatedBy` | `String` | Optional | Identity of the creator of this Conversation. | String getCreatedBy() | setCreatedBy(String createdBy) |
| `NotificationLevel` | [`ServiceUserConversationNotificationLevel`](../../doc/models/service-user-conversation-notification-level.md) | Optional | The Notification Level of this User Conversation. One of `default` or `muted`. | ServiceUserConversationNotificationLevel getNotificationLevel() | setNotificationLevel(ServiceUserConversationNotificationLevel notificationLevel) |
| `UniqueName` | `String` | Optional | An application-defined string that uniquely identifies the Conversation resource. It can be used to address the resource in place of the resource's `conversation_sid` in the URL. | String getUniqueName() | setUniqueName(String uniqueName) |
| `Url` | `String` | Optional | - | String getUrl() | setUrl(String url) |
| `Links` | `Object` | Optional | Contains absolute URLs to access the [participant](https://www.twilio.com/docs/conversations/api/conversation-participant-resource) and [conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) of this conversation. | Object getLinks() | setLinks(Object links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid6",
  "chat_service_sid": "chat_service_sid0",
  "conversation_sid": "conversation_sid4",
  "unread_messages_count": 154,
  "last_read_message_index": 200,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

