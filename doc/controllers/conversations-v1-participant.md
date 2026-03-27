# Conversations V1 Participant

```java
ConversationsV1ParticipantApi conversationsV1ParticipantApi = client.getConversationsV1ParticipantApi();
```

## Class Name

`ConversationsV1ParticipantApi`

## Methods

* [Create Conversation Participant](../../doc/controllers/conversations-v1-participant.md#create-conversation-participant)
* [List Conversation Participant](../../doc/controllers/conversations-v1-participant.md#list-conversation-participant)
* [Update Conversation Participant](../../doc/controllers/conversations-v1-participant.md#update-conversation-participant)
* [Delete Conversation Participant](../../doc/controllers/conversations-v1-participant.md#delete-conversation-participant)
* [Fetch Conversation Participant](../../doc/controllers/conversations-v1-participant.md#fetch-conversation-participant)
* [Create Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#create-service-conversation-participant)
* [List Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#list-service-conversation-participant)
* [Update Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#update-service-conversation-participant)
* [Delete Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#delete-service-conversation-participant)
* [Fetch Service Conversation Participant](../../doc/controllers/conversations-v1-participant.md#fetch-service-conversation-participant)


# Create Conversation Participant

Add a new participant to the conversation

```java
CompletableFuture<ApiResponse<ConversationParticipant>> createConversationParticipantAsync(
    final String conversationSid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String identity,
    final String messagingBindingAddress,
    final String messagingBindingProxyAddress,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String messagingBindingProjectedAddress,
    final String roleSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `identity` | `String` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the Conversations SDK to communicate. Limited to 256 characters. |
| `messagingBindingAddress` | `String` | Form, Optional | The address of the participant's device, e.g. a phone or WhatsApp number. Together with the Proxy address, this determines a participant uniquely. This field (with proxy_address) is only null when the participant is interacting from an SDK endpoint (see the 'identity' field). |
| `messagingBindingProxyAddress` | `String` | Form, Optional | The address of the Twilio phone number (or WhatsApp number) that the participant is in contact with. This field, together with participant address, is only null when the participant is interacting from an SDK endpoint (see the 'identity' field). |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `messagingBindingProjectedAddress` | `String` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. Communication mask for the Conversation participant with Identity. |
| `roleSid` | `String` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationParticipant`](../../doc/models/conversation-participant.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String identity = "IDENTITY";
String messagingBindingAddress = "+15558675310";
String messagingBindingProxyAddress = "+15017122661";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"role\": \"driver\" }";
String messagingBindingProjectedAddress = "+15017122661";
String roleSid = "RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";

conversationsV1ParticipantApi.createConversationParticipantAsync(conversationSid, null, identity, messagingBindingAddress, messagingBindingProxyAddress, dateCreated, dateUpdated, attributes, messagingBindingProjectedAddress, roleSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Conversation Participant

Retrieve a list of all participants of the conversation

```java
CompletableFuture<ApiResponse<ListConversationParticipantResponse>> listConversationParticipantAsync(
    final String conversationSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for participants. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListConversationParticipantResponse`](../../doc/models/list-conversation-participant-response.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";

conversationsV1ParticipantApi.listConversationParticipantAsync(conversationSid, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Conversation Participant

Update an existing participant in the conversation

```java
CompletableFuture<ApiResponse<ConversationParticipant>> updateConversationParticipantAsync(
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String roleSid,
    final String messagingBindingProxyAddress,
    final String messagingBindingProjectedAddress,
    final String identity,
    final Integer lastReadMessageIndex,
    final String lastReadTimestamp)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `roleSid` | `String` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |
| `messagingBindingProxyAddress` | `String` | Form, Optional | The address of the Twilio phone number that the participant is in contact with. 'null' value will remove it. |
| `messagingBindingProjectedAddress` | `String` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. 'null' value will remove it. |
| `identity` | `String` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the Conversations SDK to communicate. Limited to 256 characters. |
| `lastReadMessageIndex` | `Integer` | Form, Optional | Index of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |
| `lastReadTimestamp` | `String` | Form, Optional | Timestamp of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationParticipant`](../../doc/models/conversation-participant.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"role\": \"driver\" }";
String roleSid = "RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String messagingBindingProjectedAddress = "+15017122661";

conversationsV1ParticipantApi.updateConversationParticipantAsync(conversationSid, sid, null, dateCreated, dateUpdated, attributes, roleSid, null, messagingBindingProjectedAddress, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Conversation Participant

Remove a participant from the conversation

```java
CompletableFuture<ApiResponse<Void>> deleteConversationParticipantAsync(
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1ParticipantApi.deleteConversationParticipantAsync(conversationSid, sid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Conversation Participant

Fetch a participant of the conversation

```java
CompletableFuture<ApiResponse<ConversationParticipant>> fetchConversationParticipantAsync(
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Alternatively, you can pass a Participant's `identity` rather than the SID. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationParticipant`](../../doc/models/conversation-participant.md).

## Example Usage

```java
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1ParticipantApi.fetchConversationParticipantAsync(conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Service Conversation Participant

Add a new participant to the conversation in a specific service

```java
CompletableFuture<ApiResponse<ServiceConversationParticipant>> createServiceConversationParticipantAsync(
    final String chatServiceSid,
    final String conversationSid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String identity,
    final String messagingBindingAddress,
    final String messagingBindingProxyAddress,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String attributes,
    final String messagingBindingProjectedAddress,
    final String roleSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `identity` | `String` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the [Conversation SDK](https://www.twilio.com/docs/conversations/sdk-overview) to communicate. Limited to 256 characters. |
| `messagingBindingAddress` | `String` | Form, Optional | The address of the participant's device, e.g. a phone or WhatsApp number. Together with the Proxy address, this determines a participant uniquely. This field (with `proxy_address`) is only null when the participant is interacting from an SDK endpoint (see the `identity` field). |
| `messagingBindingProxyAddress` | `String` | Form, Optional | The address of the Twilio phone number (or WhatsApp number) that the participant is in contact with. This field, together with participant address, is only null when the participant is interacting from an SDK endpoint (see the `identity` field). |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date on which this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date on which this resource was last updated. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set `{}` will be returned. |
| `messagingBindingProjectedAddress` | `String` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. |
| `roleSid` | `String` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationParticipant`](../../doc/models/service-conversation-participant.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String identity = "IDENTITY";
String messagingBindingAddress = "+15558675310";
String messagingBindingProxyAddress = "+15017122661";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"role\": \"driver\" }";
String messagingBindingProjectedAddress = "+15017122661";
String roleSid = "RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";

conversationsV1ParticipantApi.createServiceConversationParticipantAsync(chatServiceSid, conversationSid, null, identity, messagingBindingAddress, messagingBindingProxyAddress, dateCreated, dateUpdated, attributes, messagingBindingProjectedAddress, roleSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Service Conversation Participant

Retrieve a list of all participants of the conversation

```java
CompletableFuture<ApiResponse<ListServiceConversationParticipantResponse>> listServiceConversationParticipantAsync(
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
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for participants. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 100.<br><br>**Constraints**: `>= 1`, `<= 100` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListServiceConversationParticipantResponse`](../../doc/models/list-service-conversation-participant-response.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";

conversationsV1ParticipantApi.listServiceConversationParticipantAsync(chatServiceSid, conversationSid, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Service Conversation Participant

Update an existing participant in the conversation

```java
CompletableFuture<ApiResponse<ServiceConversationParticipant>> updateServiceConversationParticipantAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String identity,
    final String attributes,
    final String roleSid,
    final String messagingBindingProxyAddress,
    final String messagingBindingProjectedAddress,
    final Integer lastReadMessageIndex,
    final String lastReadTimestamp)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date on which this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date on which this resource was last updated. |
| `identity` | `String` | Form, Optional | A unique string identifier for the conversation participant as [Conversation User](https://www.twilio.com/docs/conversations/api/user-resource). This parameter is non-null if (and only if) the participant is using the [Conversation SDK](https://www.twilio.com/docs/conversations/sdk-overview) to communicate. Limited to 256 characters. |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set `{}` will be returned. |
| `roleSid` | `String` | Form, Optional | The SID of a conversation-level [Role](https://www.twilio.com/docs/conversations/api/role-resource) to assign to the participant.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^RL[0-9a-fA-F]{32}$` |
| `messagingBindingProxyAddress` | `String` | Form, Optional | The address of the Twilio phone number that the participant is in contact with. 'null' value will remove it. |
| `messagingBindingProjectedAddress` | `String` | Form, Optional | The address of the Twilio phone number that is used in Group MMS. 'null' value will remove it. |
| `lastReadMessageIndex` | `Integer` | Form, Optional | Index of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |
| `lastReadTimestamp` | `String` | Form, Optional | Timestamp of last “read” message in the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for the Participant. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationParticipant`](../../doc/models/service-conversation-participant.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String attributes = "{ \"role\": \"driver\" }";
String roleSid = "RLaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String messagingBindingProjectedAddress = "+15017122661";

conversationsV1ParticipantApi.updateServiceConversationParticipantAsync(chatServiceSid, conversationSid, sid, null, dateCreated, dateUpdated, null, attributes, roleSid, null, messagingBindingProjectedAddress, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Service Conversation Participant

Remove a participant from the conversation

```java
CompletableFuture<ApiResponse<Void>> deleteServiceConversationParticipantAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. |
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

conversationsV1ParticipantApi.deleteServiceConversationParticipantAsync(chatServiceSid, conversationSid, sid, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Service Conversation Participant

Fetch a participant of the conversation

```java
CompletableFuture<ApiResponse<ServiceConversationParticipant>> fetchServiceConversationParticipantAsync(
    final String chatServiceSid,
    final String conversationSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Participant resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `conversationSid` | `String` | Template, Required | The unique ID of the [Conversation](https://www.twilio.com/docs/conversations/api/conversation-resource) for this participant. |
| `sid` | `String` | Template, Required | A 34 character string that uniquely identifies this resource. Alternatively, you can pass a Participant's `identity` rather than the SID. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationParticipant`](../../doc/models/service-conversation-participant.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String conversationSid = "ConversationSid0";
String sid = "Sid8";

conversationsV1ParticipantApi.fetchServiceConversationParticipantAsync(chatServiceSid, conversationSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

