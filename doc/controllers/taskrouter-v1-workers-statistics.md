# Taskrouter V1 Workers Statistics

```java
TaskrouterV1WorkersStatisticsApi taskrouterV1WorkersStatisticsApi = client.getTaskrouterV1WorkersStatisticsApi();
```

## Class Name

`TaskrouterV1WorkersStatisticsApi`


# Fetch Worker Statistics

```java
CompletableFuture<ApiResponse<WorkerStatistics>> fetchWorkerStatisticsAsync(
    final String workspaceSid,
    final Integer minutes,
    final LocalDateTime startDate,
    final LocalDateTime endDate,
    final String taskQueueSid,
    final String taskQueueName,
    final String friendlyName,
    final String taskChannel)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Worker to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `minutes` | `Integer` | Query, Optional | Only calculate statistics since this many minutes in the past. The default 15 minutes. This is helpful for displaying statistics for the last 15 minutes, 240 minutes (4 hours), and 480 minutes (8 hours) to see trends. |
| `startDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `endDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `taskQueueSid` | `String` | Query, Optional | The SID of the TaskQueue for which to fetch Worker statistics.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `taskQueueName` | `String` | Query, Optional | The `friendly_name` of the TaskQueue for which to fetch Worker statistics. |
| `friendlyName` | `String` | Query, Optional | Only include Workers with `friendly_name` values that match this parameter. |
| `taskChannel` | `String` | Query, Optional | Only calculate statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkerStatistics`](../../doc/models/worker-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
Integer minutes = 1;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");

taskrouterV1WorkersStatisticsApi.fetchWorkerStatisticsAsync(workspaceSid, minutes, startDate, endDate, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

