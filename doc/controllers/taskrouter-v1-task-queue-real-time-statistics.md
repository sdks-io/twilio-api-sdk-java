# Taskrouter V1 Task Queue Real Time Statistics

```java
TaskrouterV1TaskQueueRealTimeStatisticsApi taskrouterV1TaskQueueRealTimeStatisticsApi = client.getTaskrouterV1TaskQueueRealTimeStatisticsApi();
```

## Class Name

`TaskrouterV1TaskQueueRealTimeStatisticsApi`


# Fetch Task Queue Real Time Statistics

```java
CompletableFuture<ApiResponse<TaskQueueRealTimeStatistics>> fetchTaskQueueRealTimeStatisticsAsync(
    final String workspaceSid,
    final String taskQueueSid,
    final String taskChannel)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the TaskQueue to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskQueueSid` | `String` | Template, Required | The SID of the TaskQueue for which to fetch statistics.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `taskChannel` | `String` | Query, Optional | The TaskChannel for which to fetch statistics. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskQueueRealTimeStatistics`](../../doc/models/task-queue-real-time-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String taskQueueSid = "TaskQueueSid8";
String taskChannel = "voice";

taskrouterV1TaskQueueRealTimeStatisticsApi.fetchTaskQueueRealTimeStatisticsAsync(workspaceSid, taskQueueSid, taskChannel).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

