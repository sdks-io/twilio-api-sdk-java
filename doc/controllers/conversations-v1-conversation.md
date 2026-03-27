# Conversations V1 Conversation

```java
ConversationsV1ConversationApi conversationsV1ConversationApi = client.getConversationsV1ConversationApi();
```

## Class Name

`ConversationsV1ConversationApi`

## Methods

* [Create Conversation](../../doc/controllers/conversations-v1-conversation.md#create-conversation)
* [List Conversation](../../doc/controllers/conversations-v1-conversation.md#list-conversation)
* [Update Conversation](../../doc/controllers/conversations-v1-conversation.md#update-conversation)
* [Delete Conversation](../../doc/controllers/conversations-v1-conversation.md#delete-conversation)
* [Fetch Conversation](../../doc/controllers/conversations-v1-conversation.md#fetch-conversation)
* [Create Service Conversation](../../doc/controllers/conversations-v1-conversation.md#create-service-conversation)
* [List Service Conversation](../../doc/controllers/conversations-v1-conversation.md#list-service-conversation)
* [Update Service Conversation](../../doc/controllers/conversations-v1-conversation.md#update-service-conversation)
* [Delete Service Conversation](../../doc/controllers/conversations-v1-conversation.md#delete-service-conversation)
* [Fetch Service Conversation](../../doc/controllers/conversations-v1-conversation.md#fetch-service-conversation)


# Create Conversation

Create a new conversation in your account's default service

```java
CompletableFuture<ApiResponse<Conversation>> createConversationAsync(
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String friendlyName,
    final String uniqueName,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String messagingServiceSid,
    final String attributes,
    final ConversationState state,
    final String timersInactive,
    final String timersClosed,
    final String bindingsEmailAddress,
    final String bindingsEmailName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `String` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `messagingServiceSid` | `String` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `state` | [`ConversationState`](../../doc/models/conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `String` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `String` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```java
String friendlyName = "friendly_name";
String uniqueName = "unique_name";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String attributes = "{ \"topic\": \"feedback\" }";
ConversationState state = ConversationState.INACTIVE;
String timersInactive = "PT1M";
String timersClosed = "PT10M";

conversationsV1ConversationApi.createConversationAsync(null, friendlyName, uniqueName, dateCreated, dateUpdated, messagingServiceSid, attributes, state, timersInactive, timersClosed, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Conversation

Retrieve a list of conversations in your account's default service

```java
CompletableFuture<ApiResponse<ListConversationResponse>> listConversationAsync(
    final String startDate,
    final String endDate,
    final ConversationState state,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `String` | Query, Optional | Specifies the beginning of the date range for filtering Conversations based on their creation date. Conversations that were created on or after this date will be included in the results. The date must be in ISO8601 format, specifically starting at the beginning of the specified date (YYYY-MM-DDT00:00:00Z), for precise filtering. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `endDate` | `String` | Query, Optional | Defines the end of the date range for filtering conversations by their creation date. Only conversations that were created on or before this date will appear in the results.  The date must be in ISO8601 format, specifically capturing up to the end of the specified date (YYYY-MM-DDT23:59:59Z), to ensure that conversations from the entire end day are included. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `state` | [`ConversationState`](../../doc/models/conversation-state.md) | Query, Optional | State for sorting and filtering list of Conversations. Can be `active`, `inactive` or `closed` |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListConversationResponse`](../../doc/models/list-conversation-response.md).

## Example Usage

```java
conversationsV1ConversationApi.listConversationAsync(null, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Conversation

Update an existing conversation in your account's default service

```java
CompletableFuture<ApiResponse<Conversation>> updateConversationAsync(
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String friendlyName,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String messagingServiceSid,
    final ConversationState state,
    final String timersInactive,
    final String timersClosed,
    final String uniqueName,
    final String bindingsEmailAddress,
    final String bindingsEmailName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingServiceSid` | `String` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `state` | [`ConversationState`](../../doc/models/conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `uniqueName` | `String` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `bindingsEmailAddress` | `String` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `String` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```java
String sid = "Sid8";
String friendlyName = "friendly_name";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"topic\": \"feedback\" }";
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaab";
ConversationState state = ConversationState.INACTIVE;
String timersInactive = "PT1M";
String timersClosed = "PT10M";
String uniqueName = "unique_name";

conversationsV1ConversationApi.updateConversationAsync(sid, null, friendlyName, dateCreated, dateUpdated, attributes, messagingServiceSid, state, timersInactive, timersClosed, uniqueName, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Conversation

Remove a conversation from your account's default service

```java
CompletableFuture<ApiResponse<Void>> deleteConversationAsync(
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String sid = "Sid8";

conversationsV1ConversationApi.deleteConversationAsync(sid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Conversation

Fetch a conversation from your account's default service

```java
CompletableFuture<ApiResponse<Conversation>> fetchConversationAsync(
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Conversation`](../../doc/models/conversation.md).

## Example Usage

```java
String sid = "Sid8";

conversationsV1ConversationApi.fetchConversationAsync(sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Service Conversation

Create a new conversation in your service

```java
CompletableFuture<ApiResponse<ServiceConversation>> createServiceConversationAsync(
    final String chatServiceSid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String friendlyName,
    final String uniqueName,
    final String attributes,
    final String messagingServiceSid,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final ServiceConversationState state,
    final String timersInactive,
    final String timersClosed,
    final String bindingsEmailAddress,
    final String bindingsEmailName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `String` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingServiceSid` | `String` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `state` | [`ServiceConversationState`](../../doc/models/service-conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `String` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `String` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversation`](../../doc/models/service-conversation.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String friendlyName = "friendly_name";
String uniqueName = "unique_name";
String attributes = "{ \"topic\": \"feedback\" }";
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
ServiceConversationState state = ServiceConversationState.INACTIVE;
String timersInactive = "PT1M";
String timersClosed = "PT10M";

conversationsV1ConversationApi.createServiceConversationAsync(chatServiceSid, null, friendlyName, uniqueName, attributes, messagingServiceSid, dateCreated, dateUpdated, state, timersInactive, timersClosed, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Service Conversation

Retrieve a list of conversations in your service

```java
CompletableFuture<ApiResponse<ListServiceConversationResponse>> listServiceConversationAsync(
    final String chatServiceSid,
    final String startDate,
    final String endDate,
    final ServiceConversationState state,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `startDate` | `String` | Query, Optional | Specifies the beginning of the date range for filtering Conversations based on their creation date. Conversations that were created on or after this date will be included in the results. The date must be in ISO8601 format, specifically starting at the beginning of the specified date (YYYY-MM-DDT00:00:00Z), for precise filtering. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `endDate` | `String` | Query, Optional | Defines the end of the date range for filtering conversations by their creation date. Only conversations that were created on or before this date will appear in the results.  The date must be in ISO8601 format, specifically capturing up to the end of the specified date (YYYY-MM-DDT23:59:59Z), to ensure that conversations from the entire end day are included. This parameter can be combined with other filters. If this filter is used, the returned list is sorted by latest conversation creation date in descending order. |
| `state` | [`ServiceConversationState`](../../doc/models/service-conversation-state.md) | Query, Optional | State for sorting and filtering list of Conversations. Can be `active`, `inactive` or `closed` |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListServiceConversationResponse`](../../doc/models/list-service-conversation-response.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";

conversationsV1ConversationApi.listServiceConversationAsync(chatServiceSid, null, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Service Conversation

Update an existing conversation in your service

```java
CompletableFuture<ApiResponse<ServiceConversation>> updateServiceConversationAsync(
    final String chatServiceSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String friendlyName,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String messagingServiceSid,
    final ServiceConversationState state,
    final String timersInactive,
    final String timersClosed,
    final String uniqueName,
    final String bindingsEmailAddress,
    final String bindingsEmailName)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingServiceSid` | `String` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `state` | [`ServiceConversationState`](../../doc/models/service-conversation-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `uniqueName` | `String` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `bindingsEmailAddress` | `String` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `String` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversation`](../../doc/models/service-conversation.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String sid = "Sid8";
String friendlyName = "friendly_name";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"topic\": \"feedback\" }";
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaab";
ServiceConversationState state = ServiceConversationState.INACTIVE;
String timersInactive = "PT1M";
String timersClosed = "PT10M";
String uniqueName = "unique_name";

conversationsV1ConversationApi.updateServiceConversationAsync(chatServiceSid, sid, null, friendlyName, dateCreated, dateUpdated, attributes, messagingServiceSid, state, timersInactive, timersClosed, uniqueName, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Service Conversation

Remove a conversation from your service

```java
CompletableFuture<ApiResponse<Void>> deleteServiceConversationAsync(
    final String chatServiceSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String sid = "Sid8";

conversationsV1ConversationApi.deleteServiceConversationAsync(chatServiceSid, sid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Service Conversation

Fetch a conversation from your service

```java
CompletableFuture<ApiResponse<ServiceConversation>> fetchServiceConversationAsync(
    final String chatServiceSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Can also be the `unique_name` of the Conversation. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversation`](../../doc/models/service-conversation.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String sid = "Sid8";

conversationsV1ConversationApi.fetchServiceConversationAsync(chatServiceSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

