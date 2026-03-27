# Taskrouter V1 Task Queue Statistics

```java
TaskrouterV1TaskQueueStatisticsApi taskrouterV1TaskQueueStatisticsApi = client.getTaskrouterV1TaskQueueStatisticsApi();
```

## Class Name

`TaskrouterV1TaskQueueStatisticsApi`


# Fetch Task Queue Statistics

```java
CompletableFuture<ApiResponse<TaskQueueStatistics>> fetchTaskQueueStatisticsAsync(
    final String workspaceSid,
    final String taskQueueSid,
    final LocalDateTime endDate,
    final Integer minutes,
    final LocalDateTime startDate,
    final String taskChannel,
    final String splitByWaitTime)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the TaskQueue to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskQueueSid` | `String` | Template, Required | The SID of the TaskQueue for which to fetch statistics.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `endDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `minutes` | `Integer` | Query, Optional | Only calculate statistics since this many minutes in the past. The default is 15 minutes. |
| `startDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `taskChannel` | `String` | Query, Optional | Only calculate real-time and cumulative statistics for the specified TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `String` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskQueueStatistics`](../../doc/models/task-queue-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String taskQueueSid = "TaskQueueSid8";
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");
Integer minutes = 1;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");

taskrouterV1TaskQueueStatisticsApi.fetchTaskQueueStatisticsAsync(workspaceSid, taskQueueSid, endDate, minutes, startDate, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

