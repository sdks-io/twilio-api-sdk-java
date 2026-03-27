
# Service Webhook Configuration

*This model accepts additional fields of type Object.*

## Structure

`ServiceWebhookConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this service.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `ChatServiceSid` | `String` | Optional | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` | String getChatServiceSid() | setChatServiceSid(String chatServiceSid) |
| `PreWebhookUrl` | `String` | Optional | The absolute url the pre-event webhook request should be sent to. | String getPreWebhookUrl() | setPreWebhookUrl(String preWebhookUrl) |
| `PostWebhookUrl` | `String` | Optional | The absolute url the post-event webhook request should be sent to. | String getPostWebhookUrl() | setPostWebhookUrl(String postWebhookUrl) |
| `Filters` | `List<String>` | Optional | The list of events that your configured webhook targets will receive. Events not configured here will not fire. Possible values are `onParticipantAdd`, `onParticipantAdded`, `onDeliveryUpdated`, `onConversationUpdated`, `onConversationRemove`, `onParticipantRemove`, `onConversationUpdate`, `onMessageAdd`, `onMessageRemoved`, `onParticipantUpdated`, `onConversationAdded`, `onMessageAdded`, `onConversationAdd`, `onConversationRemoved`, `onParticipantUpdate`, `onMessageRemove`, `onMessageUpdated`, `onParticipantRemoved`, `onMessageUpdate` or `onConversationStateUpdated`. | List<String> getFilters() | setFilters(List<String> filters) |
| `Method` | [`ServiceWebhookConfigurationMethod`](../../doc/models/service-webhook-configuration-method.md) | Optional | The HTTP method to be used when sending a webhook request. One of `GET` or `POST`. | ServiceWebhookConfigurationMethod getMethod() | setMethod(ServiceWebhookConfigurationMethod method) |
| `Url` | `String` | Optional | An absolute API resource URL for this webhook. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid2",
  "chat_service_sid": "chat_service_sid6",
  "pre_webhook_url": "pre_webhook_url8",
  "post_webhook_url": "post_webhook_url2",
  "filters": [
    "filters6",
    "filters5"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

