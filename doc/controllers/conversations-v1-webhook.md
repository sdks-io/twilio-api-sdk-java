# Conversations V1 Webhook

```java
ConversationsV1WebhookApi conversationsV1WebhookApi = client.getConversationsV1WebhookApi();
```

## Class Name

`ConversationsV1WebhookApi`

## Methods

* [Fetch Configuration Webhook](../../doc/controllers/conversations-v1-webhook.md#fetch-configuration-webhook)
* [Update Configuration Webhook](../../doc/controllers/conversations-v1-webhook.md#update-configuration-webhook)
* [List Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#list-conversation-scoped-webhook)
* [Create Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#create-conversation-scoped-webhook)
* [Fetch Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#fetch-conversation-scoped-webhook)
* [Update Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#update-conversation-scoped-webhook)
* [Delete Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#delete-conversation-scoped-webhook)
* [Create Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#create-service-conversation-scoped-webhook)
* [List Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#list-service-conversation-scoped-webhook)
* [Update Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#update-service-conversation-scoped-webhook)
* [Delete Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#delete-service-conversation-scoped-webhook)
* [Fetch Service Conversation Scoped Webhook](../../doc/controllers/conversations-v1-webhook.md#fetch-service-conversation-scoped-webhook)
* [Update Service Webhook Configuration](../../doc/controllers/conversations-v1-webhook.md#update-service-webhook-configuration)
* [Fetch Service Webhook Configuration](../../doc/controllers/conversations-v1-webhook.md#fetch-service-webhook-configuration)


# Fetch Configuration Webhook

A Webhook resource manages a service-level set of callback URLs and their configuration for receiving all conversation events.

```java
CompletableFuture<ApiResponse<ConfigurationWebhook>> fetchConfigurationWebhookAsync()
```

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConfigurationWebhook`](../../doc/models/configuration-webhook.md).

## Example Usage

```java
conversationsV1WebhookApi.fetchConfigurationWebhookAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://example.com/pre",
  "post_webhook_url": "https://example.com/post",
  "method": "GET",
  "filters": [
    "onMessageSend",
    "onConversationUpdated"
  ],
  "target": "webhook",
  "url": "https://conversations.twilio.com/v1/Configuration/Webhooks"
}
```


# Update Configuration Webhook

A Webhook resource manages a service-level set of callback URLs and their configuration for receiving all conversation events.

```java
CompletableFuture<ApiResponse<ConfigurationWebhook>> updateConfigurationWebhookAsync(
    final String method,
    final List<String> filters,
    final String preWebhookUrl,
    final String postWebhookUrl,
    final ConfigurationWebhookTarget target)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | `String` | Form, Optional | The HTTP method to be used when sending a webhook request. |
| `filters` | `List<String>` | Form, Optional | The list of webhook event triggers that are enabled for this Service: `onMessageAdded`, `onMessageUpdated`, `onMessageRemoved`, `onMessageAdd`, `onMessageUpdate`, `onMessageRemove`, `onConversationUpdated`, `onConversationRemoved`, `onConversationAdd`, `onConversationAdded`, `onConversationRemove`, `onConversationUpdate`, `onConversationStateUpdated`, `onParticipantAdded`, `onParticipantUpdated`, `onParticipantRemoved`, `onParticipantAdd`, `onParticipantRemove`, `onParticipantUpdate`, `onDeliveryUpdated`, `onUserAdded`, `onUserUpdate`, `onUserUpdated` |
| `preWebhookUrl` | `String` | Form, Optional | The absolute url the pre-event webhook request should be sent to. |
| `postWebhookUrl` | `String` | Form, Optional | The absolute url the post-event webhook request should be sent to. |
| `target` | [`ConfigurationWebhookTarget`](../../doc/models/configuration-webhook-target.md) | Form, Optional | The routing target of the webhook. Can be ordinary or route internally to Flex |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConfigurationWebhook`](../../doc/models/configuration-webhook.md).

## Example Usage

```java
String method = "GET";
List<String> filters = Arrays.asList(
    "onConversationUpdated"
);

String preWebhookUrl = "https://example.com/pre";
String postWebhookUrl = "https://example.com/post";
ConfigurationWebhookTarget target = ConfigurationWebhookTarget.WEBHOOK;

conversationsV1WebhookApi.updateConfigurationWebhookAsync(method, filters, preWebhookUrl, postWebhookUrl, target).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://example.com/pre",
  "post_webhook_url": "http://example.com/post",
  "method": "GET",
  "filters": [
    "onConversationUpdated"
  ],
  "target": "webhook",
  "url": "https://conversations.twilio.com/v1/Configuration/Webhooks"
}
```


# List Conversation Scoped Webhook

Retrieve a list of all webhooks scoped to the conversation

```java
CompletableFuture<ApiResponse<ListConversationScopedWebhookResponse>> listConversationScopedWebhookAsync(
    final String conversationSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 5, and the maximum is 5.<br><br>**Constraints**: `>= 1`, `<= 5` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListConversationScopedWebhookResponse`](../../doc/models/list-conversation-scoped-webhook-response.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";

conversationsV1WebhookApi.listConversationScopedWebhookAsync(conversationSid, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Conversation Scoped Webhook

Create a new webhook scoped to the conversation

```java
CompletableFuture<ApiResponse<ConversationScopedWebhook>> createConversationScopedWebhookAsync(
    final String conversationSid,
    final ConversationScopedWebhookTarget target,
    final String configurationUrl,
    final ConversationScopedWebhookMethod configurationMethod,
    final List<String> configurationFilters,
    final List<String> configurationTriggers,
    final String configurationFlowSid,
    final Integer configurationReplayAfter)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `target` | [`ConversationScopedWebhookTarget`](../../doc/models/conversation-scoped-webhook-target.md) | Form, Required | The target of this webhook: `webhook`, `studio`, `trigger` |
| `configurationUrl` | `String` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ConversationScopedWebhookMethod`](../../doc/models/conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `List<String>` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `List<String>` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `String` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `configurationReplayAfter` | `Integer` | Form, Optional | The message index for which and it's successors the webhook will be replayed. Not set by default |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationScopedWebhook`](../../doc/models/conversation-scoped-webhook.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
ConversationScopedWebhookTarget target = ConversationScopedWebhookTarget.WEBHOOK;
String configurationUrl = "https://example.com";
ConversationScopedWebhookMethod configurationMethod = ConversationScopedWebhookMethod.GET;
List<String> configurationFilters = Arrays.asList(
    "onMessageSent",
    "onConversationDestroyed"
);

Integer configurationReplayAfter = 7;

conversationsV1WebhookApi.createConversationScopedWebhookAsync(conversationSid, target, configurationUrl, configurationMethod, configurationFilters, null, null, configurationReplayAfter).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Conversation Scoped Webhook

Fetch the configuration of a conversation-scoped webhook

```java
CompletableFuture<ApiResponse<ConversationScopedWebhook>> fetchConversationScopedWebhookAsync(
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationScopedWebhook`](../../doc/models/conversation-scoped-webhook.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1WebhookApi.fetchConversationScopedWebhookAsync(conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Conversation Scoped Webhook

Update an existing conversation-scoped webhook

```java
CompletableFuture<ApiResponse<ConversationScopedWebhook>> updateConversationScopedWebhookAsync(
    final String conversationSid,
    final String sid,
    final String configurationUrl,
    final ConversationScopedWebhookMethod configurationMethod,
    final List<String> configurationFilters,
    final List<String> configurationTriggers,
    final String configurationFlowSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `configurationUrl` | `String` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ConversationScopedWebhookMethod`](../../doc/models/conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `List<String>` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `List<String>` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `String` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationScopedWebhook`](../../doc/models/conversation-scoped-webhook.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";
String configurationUrl = "https://example.com";
ConversationScopedWebhookMethod configurationMethod = ConversationScopedWebhookMethod.POST;
List<String> configurationTriggers = Arrays.asList(
    "keyword1",
    "keyword2"
);


conversationsV1WebhookApi.updateConversationScopedWebhookAsync(conversationSid, sid, configurationUrl, configurationMethod, null, configurationTriggers, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Conversation Scoped Webhook

Remove an existing webhook scoped to the conversation

```java
CompletableFuture<ApiResponse<Void>> deleteConversationScopedWebhookAsync(
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1WebhookApi.deleteConversationScopedWebhookAsync(conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Service Conversation Scoped Webhook

Create a new webhook scoped to the conversation in a specific service

```java
CompletableFuture<ApiResponse<ServiceConversationScopedWebhook>> createServiceConversationScopedWebhookAsync(
    final String chatServiceSid,
    final String conversationSid,
    final ServiceConversationScopedWebhookTarget target,
    final String configurationUrl,
    final ServiceConversationScopedWebhookMethod configurationMethod,
    final List<String> configurationFilters,
    final List<String> configurationTriggers,
    final String configurationFlowSid,
    final Integer configurationReplayAfter)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `target` | [`ServiceConversationScopedWebhookTarget`](../../doc/models/service-conversation-scoped-webhook-target.md) | Form, Required | The target of this webhook: `webhook`, `studio`, `trigger` |
| `configurationUrl` | `String` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ServiceConversationScopedWebhookMethod`](../../doc/models/service-conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `List<String>` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `List<String>` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `String` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |
| `configurationReplayAfter` | `Integer` | Form, Optional | The message index for which and it's successors the webhook will be replayed. Not set by default |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationScopedWebhook`](../../doc/models/service-conversation-scoped-webhook.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
ServiceConversationScopedWebhookTarget target = ServiceConversationScopedWebhookTarget.WEBHOOK;
String configurationUrl = "https://example.com";
ServiceConversationScopedWebhookMethod configurationMethod = ServiceConversationScopedWebhookMethod.GET;
List<String> configurationFilters = Arrays.asList(
    "onMessageSent",
    "onConversationDestroyed"
);

Integer configurationReplayAfter = 7;

conversationsV1WebhookApi.createServiceConversationScopedWebhookAsync(chatServiceSid, conversationSid, target, configurationUrl, configurationMethod, configurationFilters, null, null, configurationReplayAfter).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Service Conversation Scoped Webhook

Retrieve a list of all webhooks scoped to the conversation

```java
CompletableFuture<ApiResponse<ListServiceConversationScopedWebhookResponse>> listServiceConversationScopedWebhookAsync(
    final String chatServiceSid,
    final String conversationSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 5, and the maximum is 5.<br><br>**Constraints**: `>= 1`, `<= 5` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListServiceConversationScopedWebhookResponse`](../../doc/models/list-service-conversation-scoped-webhook-response.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";

conversationsV1WebhookApi.listServiceConversationScopedWebhookAsync(chatServiceSid, conversationSid, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Service Conversation Scoped Webhook

Update an existing conversation-scoped webhook

```java
CompletableFuture<ApiResponse<ServiceConversationScopedWebhook>> updateServiceConversationScopedWebhookAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid,
    final String configurationUrl,
    final ServiceConversationScopedWebhookMethod configurationMethod,
    final List<String> configurationFilters,
    final List<String> configurationTriggers,
    final String configurationFlowSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |
| `configurationUrl` | `String` | Form, Optional | The absolute url the webhook request should be sent to. |
| `configurationMethod` | [`ServiceConversationScopedWebhookMethod`](../../doc/models/service-conversation-scoped-webhook-method.md) | Form, Optional | - |
| `configurationFilters` | `List<String>` | Form, Optional | The list of events, firing webhook event for this Conversation. |
| `configurationTriggers` | `List<String>` | Form, Optional | The list of keywords, firing webhook event for this Conversation. |
| `configurationFlowSid` | `String` | Form, Optional | The studio flow SID, where the webhook should be sent to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^FW[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationScopedWebhook`](../../doc/models/service-conversation-scoped-webhook.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";
String configurationUrl = "https://example.com";
ServiceConversationScopedWebhookMethod configurationMethod = ServiceConversationScopedWebhookMethod.POST;
List<String> configurationTriggers = Arrays.asList(
    "keyword1",
    "keyword2"
);


conversationsV1WebhookApi.updateServiceConversationScopedWebhookAsync(chatServiceSid, conversationSid, sid, configurationUrl, configurationMethod, null, configurationTriggers, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Service Conversation Scoped Webhook

Remove an existing webhook scoped to the conversation

```java
CompletableFuture<ApiResponse<Void>> deleteServiceConversationScopedWebhookAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1WebhookApi.deleteServiceConversationScopedWebhookAsync(chatServiceSid, conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Service Conversation Scoped Webhook

Fetch the configuration of a conversation-scoped webhook

```java
CompletableFuture<ApiResponse<ServiceConversationScopedWebhook>> fetchServiceConversationScopedWebhookAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this webhook. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WH[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationScopedWebhook`](../../doc/models/service-conversation-scoped-webhook.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1WebhookApi.fetchServiceConversationScopedWebhookAsync(chatServiceSid, conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Service Webhook Configuration

Update a specific Webhook.

```java
CompletableFuture<ApiResponse<ServiceWebhookConfiguration>> updateServiceWebhookConfigurationAsync(
    final String chatServiceSid,
    final String preWebhookUrl,
    final String postWebhookUrl,
    final List<String> filters,
    final String method)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `preWebhookUrl` | `String` | Form, Optional | The absolute url the pre-event webhook request should be sent to. |
| `postWebhookUrl` | `String` | Form, Optional | The absolute url the post-event webhook request should be sent to. |
| `filters` | `List<String>` | Form, Optional | The list of events that your configured webhook targets will receive. Events not configured here will not fire. Possible values are `onParticipantAdd`, `onParticipantAdded`, `onDeliveryUpdated`, `onConversationUpdated`, `onConversationRemove`, `onParticipantRemove`, `onConversationUpdate`, `onMessageAdd`, `onMessageRemoved`, `onParticipantUpdated`, `onConversationAdded`, `onMessageAdded`, `onConversationAdd`, `onConversationRemoved`, `onParticipantUpdate`, `onMessageRemove`, `onMessageUpdated`, `onParticipantRemoved`, `onMessageUpdate` or `onConversationStateUpdated`. |
| `method` | `String` | Form, Optional | The HTTP method to be used when sending a webhook request. One of `GET` or `POST`. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceWebhookConfiguration`](../../doc/models/service-webhook-configuration.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String preWebhookUrl = "https://www.example.com/pre";
String postWebhookUrl = "https://www.example.com/post";
List<String> filters = Arrays.asList(
    "onMessageRemoved",
    "onParticipantAdded"
);

String method = "GET";

conversationsV1WebhookApi.updateServiceWebhookConfigurationAsync(chatServiceSid, preWebhookUrl, postWebhookUrl, filters, method).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "chat_service_sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://www.example.com/pre",
  "post_webhook_url": "https://www.example.com/post",
  "filters": [
    "onMessageRemoved",
    "onParticipantAdded"
  ],
  "method": "GET",
  "url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Configuration/Webhooks"
}
```


# Fetch Service Webhook Configuration

Fetch a specific service webhook configuration.

```java
CompletableFuture<ApiResponse<ServiceWebhookConfiguration>> fetchServiceWebhookConfigurationAsync(
    final String chatServiceSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The unique ID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceWebhookConfiguration`](../../doc/models/service-webhook-configuration.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";

conversationsV1WebhookApi.fetchServiceWebhookConfigurationAsync(chatServiceSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "chat_service_sid": "ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pre_webhook_url": "https://www.example.com/pre",
  "post_webhook_url": "https://www.example.com/post",
  "filters": [
    "onMessageRemove",
    "onParticipantAdd"
  ],
  "method": "POST",
  "url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Configuration/Webhooks"
}
```

