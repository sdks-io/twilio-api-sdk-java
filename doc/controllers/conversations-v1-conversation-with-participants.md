# Conversations V1 Conversation with Participants

```java
ConversationsV1ConversationWithParticipantsApi conversationsV1ConversationWithParticipantsApi = client.getConversationsV1ConversationWithParticipantsApi();
```

## Class Name

`ConversationsV1ConversationWithParticipantsApi`

## Methods

* [Create Conversation with Participants](../../doc/controllers/conversations-v1-conversation-with-participants.md#create-conversation-with-participants)
* [Create Service Conversation with Participants](../../doc/controllers/conversations-v1-conversation-with-participants.md#create-service-conversation-with-participants)


# Create Conversation with Participants

Create a new conversation with the list of participants in your account's default service

```java
CompletableFuture<ApiResponse<ConversationWithParticipants>> createConversationWithParticipantsAsync(
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String friendlyName,
    final String uniqueName,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String messagingServiceSid,
    final String attributes,
    final ConversationWithParticipantsState state,
    final String timersInactive,
    final String timersClosed,
    final String bindingsEmailAddress,
    final String bindingsEmailName,
    final List<String> participant)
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
| `state` | [`ConversationWithParticipantsState`](../../doc/models/conversation-with-participants-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `String` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `String` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `participant` | `List<String>` | Form, Optional | The participant to be added to the conversation in JSON format. The JSON object attributes are as parameters in [Participant Resource](https://www.twilio.com/docs/conversations/api/conversation-participant-resource). The maximum number of participants that can be added in a single request is 10. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ConversationWithParticipants`](../../doc/models/conversation-with-participants.md).

## Example Usage

```java
String friendlyName = "friendly_name";
String uniqueName = "unique_name";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String attributes = "{ \"topic\": \"feedback\" }";
ConversationWithParticipantsState state = ConversationWithParticipantsState.INACTIVE;
String timersInactive = "PT1M";
String timersClosed = "PT10M";
conversationsV1ConversationWithParticipantsApi.createConversationWithParticipantsAsync(null, friendlyName, uniqueName, dateCreated, dateUpdated, messagingServiceSid, attributes, state, timersInactive, timersClosed, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Create Service Conversation with Participants

Create a new conversation with the list of participants in your account's default service

```java
CompletableFuture<ApiResponse<ServiceConversationWithParticipants>> createServiceConversationWithParticipantsAsync(
    final String chatServiceSid,
    final ChannelWebhookEnabledType xTwilioWebhookEnabled,
    final String friendlyName,
    final String uniqueName,
    final LocalDateTime dateCreated,
    final LocalDateTime dateUpdated,
    final String messagingServiceSid,
    final String attributes,
    final ServiceConversationWithParticipantsState state,
    final String timersInactive,
    final String timersClosed,
    final String bindingsEmailAddress,
    final String bindingsEmailName,
    final List<String> participant)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `xTwilioWebhookEnabled` | [`ChannelWebhookEnabledType`](../../doc/models/channel-webhook-enabled-type.md) | Header, Optional | The X-Twilio-Webhook-Enabled HTTP request header |
| `friendlyName` | `String` | Form, Optional | The human-readable name of this conversation, limited to 256 characters. Optional. |
| `uniqueName` | `String` | Form, Optional | An application-defined string that uniquely identifies the resource. It can be used to address the resource in place of the resource's `sid` in the URL. |
| `dateCreated` | `LocalDateTime` | Form, Optional | The date that this resource was created. |
| `dateUpdated` | `LocalDateTime` | Form, Optional | The date that this resource was last updated. |
| `messagingServiceSid` | `String` | Form, Optional | The unique ID of the [Messaging Service](https://www.twilio.com/docs/messaging/api/service-resource) this conversation belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^MG[0-9a-fA-F]{32}$` |
| `attributes` | `String` | Form, Optional | An optional string metadata field you can use to store any data you wish. The string value must contain structurally valid JSON if specified.  **Note** that if the attributes are not set "{}" will be returned. |
| `state` | [`ServiceConversationWithParticipantsState`](../../doc/models/service-conversation-with-participants-state.md) | Form, Optional | Current state of this conversation. Can be either `initializing`, `active`, `inactive` or `closed` and defaults to `active` |
| `timersInactive` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `inactive` state. Minimum value for this timer is 1 minute. |
| `timersClosed` | `String` | Form, Optional | ISO8601 duration when conversation will be switched to `closed` state. Minimum value for this timer is 10 minutes. |
| `bindingsEmailAddress` | `String` | Form, Optional | The default email address that will be used when sending outbound emails in this conversation. |
| `bindingsEmailName` | `String` | Form, Optional | The default name that will be used when sending outbound emails in this conversation. |
| `participant` | `List<String>` | Form, Optional | The participant to be added to the conversation in JSON format. The JSON object attributes are as parameters in [Participant Resource](https://www.twilio.com/docs/conversations/api/conversation-participant-resource). The maximum number of participants that can be added in a single request is 10. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceConversationWithParticipants`](../../doc/models/service-conversation-with-participants.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String friendlyName = "friendly_name";
String uniqueName = "unique_name";
LocalDateTime dateCreated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:37");
LocalDateTime dateUpdated = DateTimeHelper.fromRfc8601DateTime("12/16/2015 22:18:38");
String messagingServiceSid = "MGaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String attributes = "{ \"topic\": \"feedback\" }";
ServiceConversationWithParticipantsState state = ServiceConversationWithParticipantsState.INACTIVE;
String timersInactive = "PT1M";
String timersClosed = "PT10M";
List<String> participant = Arrays.asList(
    "{ \"identity\": \"user1\" }",
    "{ \"identity\": \"user2\" }"
);

conversationsV1ConversationWithParticipantsApi.createServiceConversationWithParticipantsAsync(chatServiceSid, null, friendlyName, uniqueName, dateCreated, dateUpdated, messagingServiceSid, attributes, state, timersInactive, timersClosed, null, null, participant).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

