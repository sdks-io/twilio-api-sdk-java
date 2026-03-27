# Taskrouter V1 Worker Channel

```java
TaskrouterV1WorkerChannelApi taskrouterV1WorkerChannelApi = client.getTaskrouterV1WorkerChannelApi();
```

## Class Name

`TaskrouterV1WorkerChannelApi`

## Methods

* [List Worker Channel](../../doc/controllers/taskrouter-v1-worker-channel.md#list-worker-channel)
* [Fetch Worker Channel](../../doc/controllers/taskrouter-v1-worker-channel.md#fetch-worker-channel)
* [Update Worker Channel](../../doc/controllers/taskrouter-v1-worker-channel.md#update-worker-channel)


# List Worker Channel

```java
CompletableFuture<ApiResponse<ListWorkerChannelResponse>> listWorkerChannelAsync(
    final String workspaceSid,
    final String workerSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the WorkerChannels to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workerSid` | `String` | Template, Required | The SID of the Worker with the WorkerChannels to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListWorkerChannelResponse`](../../doc/models/list-worker-channel-response.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String workerSid = "WorkerSid0";

taskrouterV1WorkerChannelApi.listWorkerChannelAsync(workspaceSid, workerSid, null, null, null).thenAccept(result -> {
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
  "meta": {
    "first_page_url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Channels?PageSize=50&Page=0",
    "key": "channels",
    "next_page_url": null,
    "page": 0,
    "page_size": 50,
    "previous_page_url": null,
    "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Channels?PageSize=50&Page=0"
  },
  "channels": [
    {
      "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "assigned_tasks": 0,
      "available": true,
      "available_capacity_percentage": 100,
      "configured_capacity": 1,
      "date_created": "2016-04-14T17:35:54Z",
      "date_updated": "2016-04-14T17:35:54Z",
      "sid": "WCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "task_channel_sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "task_channel_unique_name": "default",
      "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Channels/WCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ]
}
```


# Fetch Worker Channel

```java
CompletableFuture<ApiResponse<WorkerChannel>> fetchWorkerChannelAsync(
    final String workspaceSid,
    final String workerSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the WorkerChannel to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workerSid` | `String` | Template, Required | The SID of the Worker with the WorkerChannel to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the WorkerChannel to fetch. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkerChannel`](../../doc/models/worker-channel.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String workerSid = "WorkerSid0";
String sid = "Sid8";

taskrouterV1WorkerChannelApi.fetchWorkerChannelAsync(workspaceSid, workerSid, sid).thenAccept(result -> {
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
  "assigned_tasks": 0,
  "available": true,
  "available_capacity_percentage": 100,
  "configured_capacity": 1,
  "date_created": "2016-04-14T17:35:54Z",
  "date_updated": "2016-04-14T17:35:54Z",
  "sid": "WCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_channel_sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_channel_unique_name": "default",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Channels/WCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Update Worker Channel

```java
CompletableFuture<ApiResponse<WorkerChannel>> updateWorkerChannelAsync(
    final String workspaceSid,
    final String workerSid,
    final String sid,
    final Integer capacity,
    final Boolean available)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the WorkerChannel to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workerSid` | `String` | Template, Required | The SID of the Worker with the WorkerChannel to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the WorkerChannel to update. |
| `capacity` | `Integer` | Form, Optional | The total number of Tasks that the Worker should handle for the TaskChannel type. TaskRouter creates reservations for Tasks of this TaskChannel type up to the specified capacity. If the capacity is 0, no new reservations will be created. |
| `available` | `Boolean` | Form, Optional | Whether the WorkerChannel is available. Set to `false` to prevent the Worker from receiving any new Tasks of this TaskChannel type. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkerChannel`](../../doc/models/worker-channel.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String workerSid = "WorkerSid0";
String sid = "Sid8";
Integer capacity = 3;

taskrouterV1WorkerChannelApi.updateWorkerChannelAsync(workspaceSid, workerSid, sid, capacity, null).thenAccept(result -> {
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
  "assigned_tasks": 0,
  "available": true,
  "available_capacity_percentage": 100,
  "configured_capacity": 3,
  "date_created": "2016-04-14T17:35:54Z",
  "date_updated": "2016-04-14T17:35:54Z",
  "sid": "WCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_channel_sid": "TCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_channel_unique_name": "default",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Channels/WCaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

