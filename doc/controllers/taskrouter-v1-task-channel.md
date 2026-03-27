# Taskrouter V1 Task Channel

```java
TaskrouterV1TaskChannelApi taskrouterV1TaskChannelApi = client.getTaskrouterV1TaskChannelApi();
```

## Class Name

`TaskrouterV1TaskChannelApi`

## Methods

* [Fetch Task Channel](../../doc/controllers/taskrouter-v1-task-channel.md#fetch-task-channel)
* [Update Task Channel](../../doc/controllers/taskrouter-v1-task-channel.md#update-task-channel)
* [Delete Task Channel](../../doc/controllers/taskrouter-v1-task-channel.md#delete-task-channel)
* [List Task Channel](../../doc/controllers/taskrouter-v1-task-channel.md#list-task-channel)
* [Create Task Channel](../../doc/controllers/taskrouter-v1-task-channel.md#create-task-channel)


# Fetch Task Channel

Types of tasks

```java
CompletableFuture<ApiResponse<TaskChannel>> fetchTaskChannelAsync(
    final String workspaceSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Task Channel to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the Task Channel resource to fetch. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskChannel`](../../doc/models/task-channel.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String sid = "Sid8";

taskrouterV1TaskChannelApi.fetchTaskChannelAsync(workspaceSid, sid).thenAccept(result -> {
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
  "date_created": "2016-04-14T17:35:54Z",
  "date_updated": "2016-04-14T17:35:54Z",
  "friendly_name": "Default",
  "sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "unique_name": "default",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskChannels/TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "channel_optimized_routing": true,
  "links": {
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  }
}
```


# Update Task Channel

Types of tasks

```java
CompletableFuture<ApiResponse<TaskChannel>> updateTaskChannelAsync(
    final String workspaceSid,
    final String sid,
    final String friendlyName,
    final Boolean channelOptimizedRouting)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Task Channel to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the Task Channel resource to update. |
| `friendlyName` | `String` | Form, Optional | A descriptive string that you create to describe the Task Channel. It can be up to 64 characters long. |
| `channelOptimizedRouting` | `Boolean` | Form, Optional | Whether the TaskChannel should prioritize Workers that have been idle. If `true`, Workers that have been idle the longest are prioritized. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskChannel`](../../doc/models/task-channel.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String sid = "Sid8";
String friendlyName = "Outbound Voice";
Boolean channelOptimizedRouting = true;

taskrouterV1TaskChannelApi.updateTaskChannelAsync(workspaceSid, sid, friendlyName, channelOptimizedRouting).thenAccept(result -> {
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
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "Default",
  "unique_name": "default",
  "date_created": "2016-04-14T17:35:54Z",
  "date_updated": "2016-04-14T17:35:54Z",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskChannels/TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "channel_optimized_routing": true,
  "links": {
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  }
}
```


# Delete Task Channel

Types of tasks

```java
CompletableFuture<ApiResponse<Void>> deleteTaskChannelAsync(
    final String workspaceSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Task Channel to delete.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the Task Channel resource to delete. |

## Server

`Server.DEFAULT4`

## Response Type

`void`

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String sid = "Sid8";

taskrouterV1TaskChannelApi.deleteTaskChannelAsync(workspaceSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Task Channel

Types of tasks

```java
CompletableFuture<ApiResponse<ListTaskChannelResponse>> listTaskChannelAsync(
    final String workspaceSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Task Channel to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListTaskChannelResponse`](../../doc/models/list-task-channel-response.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";

taskrouterV1TaskChannelApi.listTaskChannelAsync(workspaceSid, null, null, null).thenAccept(result -> {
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
  "channels": [
    {
      "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "date_created": "2016-04-14T17:35:54Z",
      "date_updated": "2016-04-14T17:35:54Z",
      "friendly_name": "Default",
      "sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "unique_name": "default",
      "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskChannels/TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "channel_optimized_routing": true,
      "links": {
        "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
      }
    }
  ],
  "meta": {
    "first_page_url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskChannels?PageSize=50&Page=0",
    "key": "channels",
    "next_page_url": null,
    "page": 0,
    "page_size": 50,
    "previous_page_url": null,
    "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskChannels?PageSize=50&Page=0"
  }
}
```


# Create Task Channel

Types of tasks

```java
CompletableFuture<ApiResponse<TaskChannel>> createTaskChannelAsync(
    final String workspaceSid,
    final String friendlyName,
    final String uniqueName,
    final Boolean channelOptimizedRouting)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace that the new Task Channel belongs to.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `friendlyName` | `String` | Form, Required | A descriptive string that you create to describe the Task Channel. It can be up to 64 characters long. |
| `uniqueName` | `String` | Form, Required | An application-defined string that uniquely identifies the Task Channel, such as `voice` or `sms`. |
| `channelOptimizedRouting` | `Boolean` | Form, Optional | Whether the Task Channel should prioritize Workers that have been idle. If `true`, Workers that have been idle the longest are prioritized. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskChannel`](../../doc/models/task-channel.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String friendlyName = "Outbound Voice";
String uniqueName = "ovoice";

taskrouterV1TaskChannelApi.createTaskChannelAsync(workspaceSid, friendlyName, uniqueName, null).thenAccept(result -> {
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
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "friendly_name": "Outbound Voice",
  "unique_name": "ovoice",
  "date_created": "2016-04-14T17:35:54Z",
  "date_updated": "2016-04-14T17:35:54Z",
  "channel_optimized_routing": true,
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/TaskChannels/TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "links": {
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  }
}
```

