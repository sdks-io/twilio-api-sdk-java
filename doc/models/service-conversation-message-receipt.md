
# Service Conversation Message Receipt

*This model accepts additional fields of type Object.*

## Structure

`ServiceConversationMessageReceipt`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ChatServiceSid` | `String` | Optional | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Message resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` | String getChatServiceSid() | setChatServiceSid(String chatServiceSid) |
| `ConversationSid` | `String` | Optional | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CH[0-9a-fA-F]{32}$` | String getConversationSid() | setConversationSid(String conversationSid) |
| `MessageSid` | `String` | Optional | The SID of the message within a [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) the delivery receipt belongs to<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` | String getMessageSid() | setMessageSid(String messageSid) |
| `Sid` | `String` | Optional | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^DY[0-9a-fA-F]{32}$` | String getSid() | setSid(String sid) |
| `ChannelMessageSid` | `String` | Optional | A messaging channel-specific identifier for the message delivered to participant e.g. `SMxx` for SMS, `WAxx` for Whatsapp etc.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^[a-zA-Z]{2}[0-9a-fA-F]{32}$` | String getChannelMessageSid() | setChannelMessageSid(String channelMessageSid) |
| `ParticipantSid` | `String` | Optional | The unique ID of the participant the delivery receipt belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MB[0-9a-fA-F]{32}$` | String getParticipantSid() | setParticipantSid(String participantSid) |
| `Status` | [`ServiceConversationMessageReceiptDeliveryStatus`](../../doc/models/service-conversation-message-receipt-delivery-status.md) | Optional | The message delivery status, can be `read`, `failed`, `delivered`, `undelivered`, `sent` or null. | ServiceConversationMessageReceiptDeliveryStatus getStatus() | setStatus(ServiceConversationMessageReceiptDeliveryStatus status) |
| `ErrorCode` | `Integer` | Optional | The message [delivery error code](https://www.twilio.com/docs/sms/api/message-resource#delivery-related-errors) for a `failed` status,<br><br>**Default**: `0` | Integer getErrorCode() | setErrorCode(Integer errorCode) |
| `DateCreated` | `LocalDateTime` | Optional | The date that this resource was created. | LocalDateTime getDateCreated() | setDateCreated(LocalDateTime dateCreated) |
| `DateUpdated` | `LocalDateTime` | Optional | The date that this resource was last updated. `null` if the delivery receipt has not been updated. | LocalDateTime getDateUpdated() | setDateUpdated(LocalDateTime dateUpdated) |
| `Url` | `String` | Optional | An absolute API resource URL for this delivery receipt. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "error_code": 0,
  "account_sid": "account_sid8",
  "chat_service_sid": "chat_service_sid2",
  "conversation_sid": "conversation_sid2",
  "message_sid": "message_sid0",
  "sid": "sid6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

