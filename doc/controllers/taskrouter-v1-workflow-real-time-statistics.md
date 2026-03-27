# Taskrouter V1 Workflow Real Time Statistics

```java
TaskrouterV1WorkflowRealTimeStatisticsApi taskrouterV1WorkflowRealTimeStatisticsApi = client.getTaskrouterV1WorkflowRealTimeStatisticsApi();
```

## Class Name

`TaskrouterV1WorkflowRealTimeStatisticsApi`


# Fetch Workflow Real Time Statistics

```java
CompletableFuture<ApiResponse<WorkflowRealTimeStatistics>> fetchWorkflowRealTimeStatisticsAsync(
    final String workspaceSid,
    final String workflowSid,
    final String taskChannel)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Workflow to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `workflowSid` | `String` | Template, Required | Returns the list of Tasks that are being controlled by the Workflow with the specified SID value.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `taskChannel` | `String` | Query, Optional | Only calculate real-time statistics on this TaskChannel. Can be the TaskChannel's SID or its `unique_name`, such as `voice`, `sms`, or `default`. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WorkflowRealTimeStatistics`](../../doc/models/workflow-real-time-statistics.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String workflowSid = "WorkflowSid4";
String taskChannel = "voice";

taskrouterV1WorkflowRealTimeStatisticsApi.fetchWorkflowRealTimeStatisticsAsync(workspaceSid, workflowSid, taskChannel).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

