# Taskrouter V1 Event

```java
TaskrouterV1EventApi taskrouterV1EventApi = client.getTaskrouterV1EventApi();
```

## Class Name

`TaskrouterV1EventApi`

## Methods

* [Fetch Event](../../doc/controllers/taskrouter-v1-event.md#fetch-event)
* [List Event](../../doc/controllers/taskrouter-v1-event.md#list-event)


# Fetch Event

```java
CompletableFuture<ApiResponse<Event>> fetchEventAsync(
    final String workspaceSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Event to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the Event resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^EV[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Event`](../../doc/models/event.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String sid = "Sid8";

taskrouterV1EventApi.fetchEventAsync(workspaceSid, sid).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# List Event

```java
CompletableFuture<ApiResponse<ListEventResponse>> listEventAsync(
    final String workspaceSid,
    final LocalDateTime endDate,
    final String eventType,
    final Integer minutes,
    final String reservationSid,
    final LocalDateTime startDate,
    final String taskQueueSid,
    final String taskSid,
    final String workerSid,
    final String workflowSid,
    final String taskChannel,
    final String sid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the Events to read. Returns only the Events that pertain to the specified Workspace.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `endDate` | `LocalDateTime` | Query, Optional | Only include Events that occurred on or before this date, specified in GMT as an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date-time. |
| `eventType` | `String` | Query, Optional | The type of Events to read. Returns only Events of the type specified. |
| `minutes` | `Integer` | Query, Optional | The period of events to read in minutes. Returns only Events that occurred since this many minutes in the past. The default is `15` minutes. Task Attributes for Events occuring more 43,200 minutes ago will be redacted. |
| `reservationSid` | `String` | Query, Optional | The SID of the Reservation with the Events to read. Returns only Events that pertain to the specified Reservation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WR[0-9a-fA-F]{32}$` |
| `startDate` | `LocalDateTime` | Query, Optional | Only include Events from on or after this date and time, specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format. Task Attributes for Events older than 30 days will be redacted. |
| `taskQueueSid` | `String` | Query, Optional | The SID of the TaskQueue with the Events to read. Returns only the Events that pertain to the specified TaskQueue.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WQ[0-9a-fA-F]{32}$` |
| `taskSid` | `String` | Query, Optional | The SID of the Task with the Events to read. Returns only the Events that pertain to the specified Task.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `workerSid` | `String` | Query, Optional | The SID of the Worker with the Events to read. Returns only the Events that pertain to the specified Worker.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `workflowSid` | `String` | Query, Optional | The SID of the Workflow with the Events to read. Returns only the Events that pertain to the specified Workflow.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` |
| `taskChannel` | `String` | Query, Optional | The TaskChannel with the Events to read. Returns only the Events that pertain to the specified TaskChannel. |
| `sid` | `String` | Query, Optional | The SID of the Event resource to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^EV[0-9a-fA-F]{32}$` |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListEventResponse`](../../doc/models/list-event-response.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
LocalDateTime endDate = DateTimeHelper.fromRfc8601DateTime("01/03/2008 00:00:00");
String eventType = "reservation.created";
String reservationSid = "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
LocalDateTime startDate = DateTimeHelper.fromRfc8601DateTime("01/02/2008 00:00:00");
String taskQueueSid = "WQaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String taskSid = "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String workerSid = "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";
String workflowSid = "WWaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";

taskrouterV1EventApi.listEventAsync(workspaceSid, endDate, eventType, null, reservationSid, startDate, taskQueueSid, taskSid, workerSid, workflowSid, null, null, null, null, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

