# Taskrouter V1 Workspace Statistics

```java
TaskrouterV1WorkspaceStatisticsApi taskrouterV1WorkspaceStatisticsApi = client.getTaskrouterV1WorkspaceStatisticsApi();
```

## Class Name

`TaskrouterV1WorkspaceStatisticsApi`


# Fetch Workspace Statistics

```java
CompletableFuture<ApiResponse<WorkspaceStatistics>> fetchWorkspaceStatisticsAsync(
    final String workspaceSid,
    final Integer minutes,
    final LocalDateTime startDate,
    final LocalDateTime endDate,
    final String taskChannel,
    final String splitByWaitTime)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `minutes` | `Integer` | Query, Optional | Only calculate statistics since this many minutes in the past. The default 15 minutes. This is helpful for displaying statistics for the last 15 minutes, 240 minutes (4 hours), and 480 minutes (8 hours) to see trends. |
| `startDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and later, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. |
| `endDate` | `LocalDateTime` | Query, Optional | Only calculate statistics from this date and time and earlier, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `taskChannel` | `String` | Query, Optional | Only calculate statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |
| `splitByWaitTime` | `String` | Query, Optional | A comma separated list of values that describes the thresholds, in seconds, to calculate statistics on. For each threshold specified, the number of Tasks canceled and reservations accepted above and below the specified thresholds in seconds are computed. For example, `5,30` would show splits of Tasks that were canceled or accepted before and after 5 seconds and before and after 30 seconds. This can be used to show short abandoned Tasks or Tasks that failed to meet an SLA. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkspaceStatistics`](../../doc/models/workspace-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
Integer minutes = 1;
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");

taskrouterV1WorkspaceStatisticsApi.fetchWorkspaceStatisticsAsync(workspaceSid, minutes, startDate, endDate, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

