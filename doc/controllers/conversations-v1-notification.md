# Conversations V1 Notification

```java
ConversationsV1NotificationApi conversationsV1NotificationApi = client.getConversationsV1NotificationApi();
```

## Class Name

`ConversationsV1NotificationApi`

## Methods

* [Update Service Notification](../../doc/controllers/conversations-v1-notification.md#update-service-notification)
* [Fetch Service Notification](../../doc/controllers/conversations-v1-notification.md#fetch-service-notification)


# Update Service Notification

Update push notification service settings

```java
CompletableFuture<ApiResponse<ServiceNotification>> updateServiceNotificationAsync(
    final String chatServiceSid,
    final Boolean logEnabled,
    final Boolean newMessageEnabled,
    final String newMessageTemplate,
    final String newMessageSound,
    final Boolean newMessageBadgeCountEnabled,
    final Boolean addedToConversationEnabled,
    final String addedToConversationTemplate,
    final String addedToConversationSound,
    final Boolean removedFromConversationEnabled,
    final String removedFromConversationTemplate,
    final String removedFromConversationSound,
    final Boolean newMessageWithMediaEnabled,
    final String newMessageWithMediaTemplate)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Configuration applies to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `logEnabled` | `Boolean` | Form, Optional | Weather the notification logging is enabled. |
| `newMessageEnabled` | `Boolean` | Form, Optional | Whether to send a notification when a new message is added to a conversation. The default is `false`. |
| `newMessageTemplate` | `String` | Form, Optional | The template to use to create the notification text displayed when a new message is added to a conversation and `new_message.enabled` is `true`. |
| `newMessageSound` | `String` | Form, Optional | The name of the sound to play when a new message is added to a conversation and `new_message.enabled` is `true`. |
| `newMessageBadgeCountEnabled` | `Boolean` | Form, Optional | Whether the new message badge is enabled. The default is `false`. |
| `addedToConversationEnabled` | `Boolean` | Form, Optional | Whether to send a notification when a participant is added to a conversation. The default is `false`. |
| `addedToConversationTemplate` | `String` | Form, Optional | The template to use to create the notification text displayed when a participant is added to a conversation and `added_to_conversation.enabled` is `true`. |
| `addedToConversationSound` | `String` | Form, Optional | The name of the sound to play when a participant is added to a conversation and `added_to_conversation.enabled` is `true`. |
| `removedFromConversationEnabled` | `Boolean` | Form, Optional | Whether to send a notification to a user when they are removed from a conversation. The default is `false`. |
| `removedFromConversationTemplate` | `String` | Form, Optional | The template to use to create the notification text displayed to a user when they are removed from a conversation and `removed_from_conversation.enabled` is `true`. |
| `removedFromConversationSound` | `String` | Form, Optional | The name of the sound to play to a user when they are removed from a conversation and `removed_from_conversation.enabled` is `true`. |
| `newMessageWithMediaEnabled` | `Boolean` | Form, Optional | Whether to send a notification when a new message with media/file attachments is added to a conversation. The default is `false`. |
| `newMessageWithMediaTemplate` | `String` | Form, Optional | The template to use to create the notification text displayed when a new message with media/file attachments is added to a conversation and `new_message.attachments.enabled` is `true`. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceNotification`](../../doc/models/service-notification.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
Boolean logEnabled = true;
Boolean newMessageEnabled = false;
String newMessageTemplate = "You have a new message in ${CONVERSATION} from ${PARTICIPANT}: ${MESSAGE}";
String newMessageSound = "ring";
Boolean newMessageBadgeCountEnabled = true;
Boolean addedToConversationEnabled = false;
String addedToConversationTemplate = "You have been added to a Conversation: ${CONVERSATION}";
String addedToConversationSound = "ring";
Boolean removedFromConversationEnabled = false;
String removedFromConversationTemplate = "You have been removed from a Conversation: ${CONVERSATION}";
String removedFromConversationSound = "ring";
Boolean newMessageWithMediaEnabled = false;
String newMessageWithMediaTemplate = "You have a new message in ${CONVERSATION} with ${MEDIA_COUNT} media files: ${MEDIA}";

conversationsV1NotificationApi.updateServiceNotificationAsync(chatServiceSid, logEnabled, newMessageEnabled, newMessageTemplate, newMessageSound, newMessageBadgeCountEnabled, addedToConversationEnabled, addedToConversationTemplate, addedToConversationSound, removedFromConversationEnabled, removedFromConversationTemplate, removedFromConversationSound, newMessageWithMediaEnabled, newMessageWithMediaTemplate).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Service Notification

Fetch push notification service settings

```java
CompletableFuture<ApiResponse<ServiceNotification>> fetchServiceNotificationAsync(
    final String chatServiceSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Configuration applies to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceNotification`](../../doc/models/service-notification.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";

conversationsV1NotificationApi.fetchServiceNotificationAsync(chatServiceSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

