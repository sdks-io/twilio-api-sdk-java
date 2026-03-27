# Taskrouter V1 Workspace Real Time Statistics

```java
TaskrouterV1WorkspaceRealTimeStatisticsApi taskrouterV1WorkspaceRealTimeStatisticsApi = client.getTaskrouterV1WorkspaceRealTimeStatisticsApi();
```

## Class Name

`TaskrouterV1WorkspaceRealTimeStatisticsApi`


# Fetch Workspace Real Time Statistics

```java
CompletableFuture<ApiResponse<WorkspaceRealTimeStatistics>> fetchWorkspaceRealTimeStatisticsAsync(
    final String workspaceSid,
    final String taskChannel)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskChannel` | `String` | Query, Optional | Only calculate real-time statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkspaceRealTimeStatistics`](../../doc/models/workspace-real-time-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String taskChannel = "voice";

taskrouterV1WorkspaceRealTimeStatisticsApi.fetchWorkspaceRealTimeStatisticsAsync(workspaceSid, taskChannel).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

