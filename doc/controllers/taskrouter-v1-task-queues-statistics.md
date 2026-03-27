# Taskrouter V1 Task Queues Statistics

```java
TaskrouterV1TaskQueuesStatisticsApi taskrouterV1TaskQueuesStatisticsApi = client.getTaskrouterV1TaskQueuesStatisticsApi();
```

## Class Name

`TaskrouterV1TaskQueuesStatisticsApi`


# List Task Queues Statistics

```java
CompletableFuture<ApiResponse<ListTaskQueuesStatisticsResponse>> listTaskQueuesStatisticsAsync(
    final String workspaceSid,
    final LocalDateTime endDate,
    final String friendlyName,
    final Integer minutes,
    final LocalDateTime startDate,
    final String taskChannel,
    final String splitByWaitTime,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the TaskQueues to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `endDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `friendlyName` | `String` | Query, Optional | The `friendly_name` of the TaskQueue statistics to read. |
| `minutes` | `Integer` | Query, Optional | Only calculate statistics since this many minutes in the past. The default is 15 minutes. |
| `startDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `taskChannel` | `String` | Query, Optional | Only calculate statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `String` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListTaskQueuesStatisticsResponse`](../../doc/models/list-task-queues-statistics-response.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");
String friendlyName = "friendly_name";
Integer minutes = 1;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");

taskrouterV1TaskQueuesStatisticsApi.listTaskQueuesStatisticsAsync(workspaceSid, endDate, friendlyName, minutes, startDate, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

