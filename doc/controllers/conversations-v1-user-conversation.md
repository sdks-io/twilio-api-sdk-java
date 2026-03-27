# Conversations V1 User Conversation

```java
ConversationsV1UserConversationApi conversationsV1UserConversationApi = client.getConversationsV1UserConversationApi();
```

## Class Name

`ConversationsV1UserConversationApi`

## Methods

* [Update Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#update-service-user-conversation)
* [Delete Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#delete-service-user-conversation)
* [Fetch Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#fetch-service-user-conversation)
* [List Service User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#list-service-user-conversation)
* [Update User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#update-user-conversation)
* [Delete User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#delete-user-conversation)
* [Fetch User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#fetch-user-conversation)
* [List User Conversation](../../doc/controllers/conversations-v1-user-conversation.md#list-user-conversation)


# Update Service User Conversation

Update a specific User Conversation.

```java
CompletableFuture<ApiResponse<ServiceUserConversation>> updateServiceUserConversationAsync(
    final String chatServiceSid,
    final String userSid,
    final String conversationSid,
    final ServiceUserConversationNotificationLevel notificationLevel,
    final LocalDateTime lastReadTimestamp,
    final Integer lastReadMessageIndex)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `String` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `notificationLevel` | [`ServiceUserConversationNotificationLevel`](../../doc/models/service-user-conversation-notification-level.md) | Form, Optional | The Notification Level of this User Conversation. One of `default` or `muted`. |
| `lastReadTimestamp` | `LocalDateTime` | Form, Optional | The date of the last message read in conversation by the user, given in ISO 8601 format. |
| `lastReadMessageIndex` | `Integer` | Form, Optional | The index of the last Message in the Conversation that the Participant has read. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceUserConversation`](../../doc/models/service-user-conversation.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String userSid = "UserSid6";
String conversationSid = "ConversationSid0";
ServiceUserConversationNotificationLevel notificationLevel = ServiceUserConversationNotificationLevel.ENUM_DEFAULT;
LocalDateTime lastReadTimestamp = DateTimeHelper.fromRfc8601DateTime("07/30/2015 20:00:00");
Integer lastReadMessageIndex = 100;

conversationsV1UserConversationApi.updateServiceUserConversationAsync(chatServiceSid, userSid, conversationSid, notificationLevel, lastReadTimestamp, lastReadMessageIndex).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Service User Conversation

Delete a specific User Conversation.

```java
CompletableFuture<ApiResponse<Void>> deleteServiceUserConversationAsync(
    final String chatServiceSid,
    final String userSid,
    final String conversationSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `String` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String userSid = "UserSid6";
String conversationSid = "ConversationSid0";

conversationsV1UserConversationApi.deleteServiceUserConversationAsync(chatServiceSid, userSid, conversationSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch Service User Conversation

Fetch a specific User Conversation.

```java
CompletableFuture<ApiResponse<ServiceUserConversation>> fetchServiceUserConversationAsync(
    final String chatServiceSid,
    final String userSid,
    final String conversationSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `String` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ServiceUserConversation`](../../doc/models/service-user-conversation.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String userSid = "UserSid6";
String conversationSid = "ConversationSid0";

conversationsV1UserConversationApi.fetchServiceUserConversationAsync(chatServiceSid, userSid, conversationSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Service User Conversation

Retrieve a list of all User Conversations for the User.

```java
CompletableFuture<ApiResponse<ListServiceUserConversationResponse>> listServiceUserConversationAsync(
    final String chatServiceSid,
    final String userSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `chatServiceSid` | `String` | Template, Required | The SID of the [Conversation Service](https://www.twilio.com/docs/conversations/api/service-resource) the Conversation resource is associated with.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^IS[0-9a-fA-F]{32}$` |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 50.<br><br>**Constraints**: `>= 1`, `<= 50` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListServiceUserConversationResponse`](../../doc/models/list-service-user-conversation-response.md).

## Example Usage

```java
String chatServiceSid = "ChatServiceSid4";
String userSid = "UserSid6";

conversationsV1UserConversationApi.listServiceUserConversationAsync(chatServiceSid, userSid, null, null, null).thenAccept(result -> {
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
  "conversations": [],
  "meta": {
    "page": 0,
    "page_size": 50,
    "first_page_url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "previous_page_url": null,
    "url": "https://conversations.twilio.com/v1/Services/ISaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "next_page_url": null,
    "key": "conversations"
  }
}
```


# Update User Conversation

Update a specific User Conversation.

```java
CompletableFuture<ApiResponse<UserConversation>> updateUserConversationAsync(
    final String userSid,
    final String conversationSid,
    final UserConversationNotificationLevel notificationLevel,
    final LocalDateTime lastReadTimestamp,
    final Integer lastReadMessageIndex)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `String` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |
| `notificationLevel` | [`UserConversationNotificationLevel`](../../doc/models/user-conversation-notification-level.md) | Form, Optional | The Notification Level of this User Conversation. One of `default` or `muted`. |
| `lastReadTimestamp` | `LocalDateTime` | Form, Optional | The date of the last message read in conversation by the user, given in ISO 8601 format. |
| `lastReadMessageIndex` | `Integer` | Form, Optional | The index of the last Message in the Conversation that the Participant has read. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UserConversation`](../../doc/models/user-conversation.md).

## Example Usage

```java
String userSid = "UserSid6";
String conversationSid = "ConversationSid0";
UserConversationNotificationLevel notificationLevel = UserConversationNotificationLevel.ENUM_DEFAULT;
LocalDateTime lastReadTimestamp = DateTimeHelper.fromRfc8601DateTime("07/30/2015 20:00:00");
Integer lastReadMessageIndex = 100;

conversationsV1UserConversationApi.updateUserConversationAsync(userSid, conversationSid, notificationLevel, lastReadTimestamp, lastReadMessageIndex).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete User Conversation

Delete a specific User Conversation.

```java
CompletableFuture<ApiResponse<Void>> deleteUserConversationAsync(
    final String userSid,
    final String conversationSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `String` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |

## Server

`Server.DEFAULT2`

## Response Type

`void`

## Example Usage

```java
String userSid = "UserSid6";
String conversationSid = "ConversationSid0";

conversationsV1UserConversationApi.deleteUserConversationAsync(userSid, conversationSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Fetch User Conversation

Fetch a specific User Conversation.

```java
CompletableFuture<ApiResponse<UserConversation>> fetchUserConversationAsync(
    final String userSid,
    final String conversationSid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `conversationSid` | `String` | Template, Required | The unique SID identifier of the Conversation. This value can be either the `sid` or the `unique_name` of the [Conversation resource](https://www.twilio.com/docs/conversations/api/conversation-resource). |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`UserConversation`](../../doc/models/user-conversation.md).

## Example Usage

```java
String userSid = "UserSid6";
String conversationSid = "ConversationSid0";

conversationsV1UserConversationApi.fetchUserConversationAsync(userSid, conversationSid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List User Conversation

Retrieve a list of all User Conversations for the User.

```java
CompletableFuture<ApiResponse<ListUserConversationResponse>> listUserConversationAsync(
    final String userSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userSid` | `String` | Template, Required | The unique SID identifier of the [User resource](https://www.twilio.com/docs/conversations/api/user-resource). This value can be either the `sid` or the `identity` of the User resource. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 50.<br><br>**Constraints**: `>= 1`, `<= 50` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT2`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListUserConversationResponse`](../../doc/models/list-user-conversation-response.md).

## Example Usage

```java
String userSid = "UserSid6";

conversationsV1UserConversationApi.listUserConversationAsync(userSid, null, null, null).thenAccept(result -> {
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
  "conversations": [],
  "meta": {
    "page": 0,
    "page_size": 50,
    "first_page_url": "https://conversations.twilio.com/v1/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "previous_page_url": null,
    "url": "https://conversations.twilio.com/v1/Users/USaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Conversations?PageSize=50&Page=0",
    "next_page_url": null,
    "key": "conversations"
  }
}
```

