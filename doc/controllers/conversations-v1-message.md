# Conversations V1 Message

```java
ConversationsV1MessageApi conversationsV1MessageApi = client.getConversationsV1MessageApi();
```

## Class Name

`ConversationsV1MessageApi`

## Methods

* [Create Conversation Message](../../doc/controllers/conversations-v1-message.md#create-conversation-message)
* [List Conversation Message](../../doc/controllers/conversations-v1-message.md#list-conversation-message)
* [Update Conversation Message](../../doc/controllers/conversations-v1-message.md#update-conversation-message)
* [Delete Conversation Message](../../doc/controllers/conversations-v1-message.md#delete-conversation-message)
* [Fetch Conversation Message](../../doc/controllers/conversations-v1-message.md#fetch-conversation-message)
* [Create Service Conversation Message](../../doc/controllers/conversations-v1-message.md#create-service-conversation-message)
* [List Service Conversation Message](../../doc/controllers/conversations-v1-message.md#list-service-conversation-message)
* [Update Service Conversation Message](../../doc/controllers/conversations-v1-message.md#update-service-conversation-message)
* [Delete Service Conversation Message](../../doc/controllers/conversations-v1-message.md#delete-service-conversation-message)
* [Fetch Service Conversation Message](../../doc/controllers/conversations-v1-message.md#fetch-service-conversation-message)


# Create Conversation Message

Add a new message to the conversation

```java
CompletableFuture<ApiResponse<ConversationMessage>> createConversationMessageAsync(
    final String conversationSid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String author,
    final String body,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String mediaSid,
    final String contentSid,
    final String contentVariables,
    final String subject)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `String` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `String` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `String` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `mediaSid` | `String` | Form, Optional | The Media SID to be attached to the new Message.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^ME[0-9a-fA-F]{32}$` |
| `contentSid` | `String` | Form, Optional | The unique ID of the multi-channel [Rich Content](https://www.twilio.com/docs/content) template, required for template-generated messages.  **Note** that if this field is set, `Body` and `MediaSid` parameters are ignored.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HX[0-9a-fA-F]{32}$` |
| `contentVariables` | `String` | Form, Optional | A structurally valid JSON string that contains values to resolve Rich Content template variables. |
| `subject` | `String` | Form, Optional | The subject of the message, can be up to 256 characters long. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationMessage`](../../doc/models/conversation-message.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String author = "message author";
String body = "Hello";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"importance\": \"high\" }";
String mediaSid = "MEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String contentSid = "HXaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String contentVariables = "{\"name\": \"John\"}";
String subject = "message subject";

conversationsV1MessageApi.createConversationMessageAsync(conversationSid, null, author, body, dateCreated, dateUpdated, attributes, mediaSid, contentSid, contentVariables, subject).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Conversation Message

Retrieve a list of all messages in the conversation

```java
CompletableFuture<ApiResponse<ListConversationMessageResponse>> listConversationMessageAsync(
    final String conversationSid,
    final ConversationMessageOrderType order,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for messages. |
| `order` | [`ConversationMessageOrderType`](../../doc/models/conversation-message-order-type.md) | Query, Optional | The sort order of the returned messages. Can be: `asc` (ascending) or `desc` (descending), with `asc` as the default. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListConversationMessageResponse`](../../doc/models/list-conversation-message-response.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
ConversationMessageOrderType order = ConversationMessageOrderType.DESC;

conversationsV1MessageApi.listConversationMessageAsync(conversationSid, order, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Conversation Message

Update an existing message in the conversation

```java
CompletableFuture<ApiResponse<ConversationMessage>> updateConversationMessageAsync(
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String author,
    final String body,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String subject)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `String` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `String` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `String` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `subject` | `String` | Form, Optional | The subject of the message, can be up to 256 characters long. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationMessage`](../../doc/models/conversation-message.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";
String author = "message author";
String body = "Hello";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"importance\": \"high\" }";

conversationsV1MessageApi.updateConversationMessageAsync(conversationSid, sid, null, author, body, dateCreated, dateUpdated, attributes, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Conversation Message

Remove a message from the conversation

```java
CompletableFuture<ApiResponse<Void>> deleteConversationMessageAsync(
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1MessageApi.deleteConversationMessageAsync(conversationSid, sid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Conversation Message

Fetch a message from the conversation

```java
CompletableFuture<ApiResponse<ConversationMessage>> fetchConversationMessageAsync(
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationMessage`](../../doc/models/conversation-message.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1MessageApi.fetchConversationMessageAsync(conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Service Conversation Message

Add a new message to the conversation in a specific service

```java
CompletableFuture<ApiResponse<ServiceConversationMessage>> createServiceConversationMessageAsync(
    final String chatServiceSid,
    final String conversationSid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String author,
    final String body,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String mediaSid,
    final String contentSid,
    final String contentVariables,
    final String subject)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `String` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `String` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `String` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `mediaSid` | `String` | Form, Optional | The Media SID to be attached to the new Message.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^ME[0-9a-fA-F]{32}$` |
| `contentSid` | `String` | Form, Optional | The unique ID of the multi-channel [Rich Content](https://www.twilio.com/docs/content) template, required for template-generated messages.  **Note** that if this field is set, `Body` and `MediaSid` parameters are ignored.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^HX[0-9a-fA-F]{32}$` |
| `contentVariables` | `String` | Form, Optional | A structurally valid JSON string that contains values to resolve Rich Content template variables. |
| `subject` | `String` | Form, Optional | The subject of the message, can be up to 256 characters long. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationMessage`](../../doc/models/service-conversation-message.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String author = "message author";
String body = "Hello";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"importance\": \"high\" }";
String mediaSid = "MEaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String contentSid = "HXaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String contentVariables = "{\"name\": \"John\"}";
String subject = "message subject";

conversationsV1MessageApi.createServiceConversationMessageAsync(chatServiceSid, conversationSid, null, author, body, dateCreated, dateUpdated, attributes, mediaSid, contentSid, contentVariables, subject).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Service Conversation Message

Retrieve a list of all messages in the conversation

```java
CompletableFuture<ApiResponse<ListServiceConversationMessageResponse>> listServiceConversationMessageAsync(
    final String chatServiceSid,
    final String conversationSid,
    final ServiceConversationMessageOrderType order,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for messages. |
| `order` | [`ServiceConversationMessageOrderType`](../../doc/models/service-conversation-message-order-type.md) | Query, Optional | The sort order of the returned messages. Can be: `asc` (ascending) or `desc` (descending), with `asc` as the default. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListServiceConversationMessageResponse`](../../doc/models/list-service-conversation-message-response.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
ServiceConversationMessageOrderType order = ServiceConversationMessageOrderType.DESC;

conversationsV1MessageApi.listServiceConversationMessageAsync(chatServiceSid, conversationSid, order, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Service Conversation Message

Update an existing message in the conversation

```java
CompletableFuture<ApiResponse<ServiceConversationMessage>> updateServiceConversationMessageAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String author,
    final String body,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String subject)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `author` | `String` | Form, Optional | The channel specific identifier of the message's author. Defaults to `system`. |
| `body` | `String` | Form, Optional | The content of the message, can be up to 1,600 characters long. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. `null` if the message has not been edited. |
| `attributes` | `String` | Form, Optional | A string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `subject` | `String` | Form, Optional | The subject of the message, can be up to 256 characters long. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationMessage`](../../doc/models/service-conversation-message.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";
String author = "message author";
String body = "Hello";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"importance\": \"high\" }";

conversationsV1MessageApi.updateServiceConversationMessageAsync(chatServiceSid, conversationSid, sid, null, author, body, dateCreated, dateUpdated, attributes, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Service Conversation Message

Remove a message from the conversation

```java
CompletableFuture<ApiResponse<Void>> deleteServiceConversationMessageAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1MessageApi.deleteServiceConversationMessageAsync(chatServiceSid, conversationSid, sid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Service Conversation Message

Fetch a message from the conversation

```java
CompletableFuture<ApiResponse<ServiceConversationMessage>> fetchServiceConversationMessageAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this message. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IM[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationMessage`](../../doc/models/service-conversation-message.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1MessageApi.fetchServiceConversationMessageAsync(chatServiceSid, conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

