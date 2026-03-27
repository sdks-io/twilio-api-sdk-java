# Taskrouter V1 Worker Statistics

```java
TaskrouterV1WorkerStatisticsApi taskrouterV1WorkerStatisticsApi = client.getTaskrouterV1WorkerStatisticsApi();
```

## Class Name

`TaskrouterV1WorkerStatisticsApi`


# Fetch Worker Instance Statistics

```java
CompletableFuture<ApiResponse<WorkerInstanceStatistics>> fetchWorkerInstanceStatisticsAsync(
    final String workspaceSid,
    final String workerSid,
    final Integer minutes,
    final LocalDateTime startDate,
    final LocalDateTime endDate,
    final String taskChannel)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the WorkerChannel to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workerSid` | `String` | Template, Required | The SID of the Worker with the WorkerChannel to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `minutes` | `Integer` | Query, Optional | Only calculate statistics since this many minutes in the past. The default 15 minutes. This is helpful for displaying statistics for the last 15 minutes, 240 minutes (4 hours), and 480 minutes (8 hours) to see trends. |
| `startDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `endDate` | `LocalDateTime` | Query, Optional | Only include usage that occurred on or before this date, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `taskChannel` | `String` | Query, Optional | Only calculate statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkerInstanceStatistics`](../../doc/models/worker-instance-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String workerSid = "WorkerSid0";
Integer minutes = 1;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");

taskrouterV1WorkerStatisticsApi.fetchWorkerInstanceStatisticsAsync(workspaceSid, workerSid, minutes, startDate, endDate, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

