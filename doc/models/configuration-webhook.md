
# Configuration Webhook

*This model accepts additional fields of type Object.*

## Structure

`ConfigurationWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The unique ID of the [Account](https://www.twilio.com/docs/iam/api/account) responsible for this conversation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `Method` | [`ConfigurationWebhookMethod`](../../doc/models/configuration-webhook-method.md) | Optional | The HTTP method to be used when sending a webhook request. | ConfigurationWebhookMethod getMethod() | setMethod(ConfigurationWebhookMethod method) |
| `Filters` | `List<String>` | Optional | The list of webhook event triggers that are enabled for this Service: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onMessageAdd`, `onMessageUpdate`, `onMessageRemove`, `onConversationUpdated`, `onConversationRemoved`, `onConversationAdd`, `onConversationAdded`, `onConversationRemove`, `onConversationUpdate`, `onConversationStateUpdated`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onParticipantAdd`, `onParticipantRemove`, `onParticipantUpdate`, `onDeliveryUpdated`, `onUserAdded`, `onUserUpdate`, `onUserUpdated` | List<String> getFilters() | setFilters(List<String> filters) |
| `PreWebhookUrl` | `String` | Optional | The absolute url the pre-event webhook request should be sent to. | String getPreWebhookUrl() | setPreWebhookUrl(String preWebhookUrl) |
| `PostWebhookUrl` | `String` | Optional | The absolute url the post-event webhook request should be sent to. | String getPostWebhookUrl() | setPostWebhookUrl(String postWebhookUrl) |
| `Target` | [`ConfigurationWebhookTarget`](../../doc/models/configuration-webhook-target.md) | Optional | The routing target of the webhook. Can be ordinary or route internally to Flex | ConfigurationWebhookTarget getTarget() | setTarget(ConfigurationWebhookTarget target) |
| `Url` | `String` | Optional | An absolute API resource API resource URL for this webhook. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid4",
  "method": "GET",
  "filters": [
    "filters8",
    "filters7"
  ],
  "pre_webhook_url": "pre_webhook_url0",
  "post_webhook_url": "post_webhook_url4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

