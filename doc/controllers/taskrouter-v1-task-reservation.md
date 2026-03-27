# Taskrouter V1 Task Reservation

```java
TaskrouterV1TaskReservationApi taskrouterV1TaskReservationApi = client.getTaskrouterV1TaskReservationApi();
```

## Class Name

`TaskrouterV1TaskReservationApi`

## Methods

* [List Task Reservation](../../doc/controllers/taskrouter-v1-task-reservation.md#list-task-reservation)
* [Fetch Task Reservation](../../doc/controllers/taskrouter-v1-task-reservation.md#fetch-task-reservation)
* [Update Task Reservation](../../doc/controllers/taskrouter-v1-task-reservation.md#update-task-reservation)


# List Task Reservation

Tasks reserved for workers

```java
CompletableFuture<ApiResponse<ListTaskReservationResponse>> listTaskReservationAsync(
    final String workspaceSid,
    final String taskSid,
    final TaskReservationStatus reservationStatus,
    final String workerSid,
    final Long pageSize,
    final Integer page,
    final String pageToken)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the TaskReservation resources to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskSid` | `String` | Template, Required | The SID of the reserved Task resource with the TaskReservation resources to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `reservationStatus` | [`TaskReservationStatus`](../../doc/models/task-reservation-status.md) | Query, Optional | Returns the list of reservations for a task with a specified ReservationStatus.  Can be: `pending`, `accepted`, `rejected`, or `timeout`. |
| `workerSid` | `String` | Query, Optional | The SID of the reserved Worker resource to read.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WK[0-9a-fA-F]{32}$` |
| `pageSize` | `Long` | Query, Optional | How many resources to return in each list page. The default is 50, and the maximum is 1000.<br><br>**Constraints**: `>= 1`, `<= 1000` |
| `page` | `Integer` | Query, Optional | The page index. This value is simply for client state.<br><br>**Constraints**: `>= 0` |
| `pageToken` | `String` | Query, Optional | The page token. This is provided by the API. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ListTaskReservationResponse`](../../doc/models/list-task-reservation-response.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String taskSid = "TaskSid8";

taskrouterV1TaskReservationApi.listTaskReservationAsync(workspaceSid, taskSid, null, null, null, null, null).thenAccept(result -> {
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
    "first_page_url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations?PageSize=50&Page=0",
    "key": "reservations",
    "next_page_url": null,
    "page": 0,
    "page_size": 50,
    "previous_page_url": null,
    "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations?PageSize=50&Page=0"
  },
  "reservations": [
    {
      "account_sid": "ACaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "date_created": "2014-05-14T10:50:02Z",
      "date_updated": "2014-05-15T16:03:42Z",
      "links": {
        "task": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "worker": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
      },
      "reservation_status": "accepted",
      "sid": "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "task_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations/WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "worker_name": "Doug",
      "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    }
  ]
}
```


# Fetch Task Reservation

Tasks reserved for workers

```java
CompletableFuture<ApiResponse<TaskReservation>> fetchTaskReservationAsync(
    final String workspaceSid,
    final String taskSid,
    final String sid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the TaskReservation resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskSid` | `String` | Template, Required | The SID of the reserved Task resource with the TaskReservation resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the TaskReservation resource to fetch.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WR[0-9a-fA-F]{32}$` |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskReservation`](../../doc/models/task-reservation.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String taskSid = "TaskSid8";
String sid = "Sid8";

taskrouterV1TaskReservationApi.fetchTaskReservationAsync(workspaceSid, taskSid, sid).thenAccept(result -> {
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
  "date_created": "2014-05-14T10:50:02Z",
  "date_updated": "2014-05-15T16:03:42Z",
  "links": {
    "task": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "worker": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "reservation_status": "accepted",
  "sid": "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations/WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "worker_name": "Doug",
  "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```


# Update Task Reservation

Tasks reserved for workers

```java
CompletableFuture<ApiResponse<TaskReservation>> updateTaskReservationAsync(
    final String workspaceSid,
    final String taskSid,
    final String sid,
    final String ifMatch,
    final TaskReservationStatus reservationStatus,
    final String workerActivitySid,
    final String instruction,
    final String dequeuePostWorkActivitySid,
    final String dequeueFrom,
    final String dequeueRecord,
    final Integer dequeueTimeout,
    final String dequeueTo,
    final String dequeueStatusCallbackUrl,
    final String callFrom,
    final String callRecord,
    final Integer callTimeout,
    final String callTo,
    final String callUrl,
    final String callStatusCallbackUrl,
    final Boolean callAccept,
    final String redirectCallSid,
    final Boolean redirectAccept,
    final String redirectUrl,
    final String to,
    final String from,
    final String statusCallback,
    final ConfigurationWebhookMethod statusCallbackMethod,
    final List<TaskReservationCallStatus> statusCallbackEvent,
    final Integer timeout,
    final Boolean record,
    final Boolean muted,
    final String beep,
    final Boolean startConferenceOnEnter,
    final Boolean endConferenceOnExit,
    final String waitUrl,
    final ConfigurationWebhookMethod waitMethod,
    final Boolean earlyMedia,
    final Integer maxParticipants,
    final String conferenceStatusCallback,
    final ConfigurationWebhookMethod conferenceStatusCallbackMethod,
    final List<TaskReservationConferenceEvent> conferenceStatusCallbackEvent,
    final String conferenceRecord,
    final String conferenceTrim,
    final String recordingChannels,
    final String recordingStatusCallback,
    final ConfigurationWebhookMethod recordingStatusCallbackMethod,
    final String conferenceRecordingStatusCallback,
    final ConfigurationWebhookMethod conferenceRecordingStatusCallbackMethod,
    final String region,
    final String sipAuthUsername,
    final String sipAuthPassword,
    final List<String> dequeueStatusCallbackEvent,
    final String postWorkActivitySid,
    final TaskReservationSupervisorMode supervisorMode,
    final String supervisor,
    final Boolean endConferenceOnCustomerExit,
    final Boolean beepOnCustomerEntrance,
    final String jitterBufferSize)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `workspaceSid` | `String` | Template, Required | The SID of the Workspace with the TaskReservation resources to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` |
| `taskSid` | `String` | Template, Required | The SID of the reserved Task resource with the TaskReservation resources to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WT[0-9a-fA-F]{32}$` |
| `sid` | `String` | Template, Required | The SID of the TaskReservation resource to update.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WR[0-9a-fA-F]{32}$` |
| `ifMatch` | `String` | Header, Optional | The If-Match HTTP request header |
| `reservationStatus` | [`TaskReservationStatus`](../../doc/models/task-reservation-status.md) | Form, Optional | The current status of the reservation. Can be: `pending`, `accepted`, `rejected`, or `timeout`. |
| `workerActivitySid` | `String` | Form, Optional | The new worker activity SID if rejecting a reservation.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` |
| `instruction` | `String` | Form, Optional | The assignment instruction for reservation. |
| `dequeuePostWorkActivitySid` | `String` | Form, Optional | The SID of the Activity resource to start after executing a Dequeue instruction.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` |
| `dequeueFrom` | `String` | Form, Optional | The Caller ID of the call to the worker when executing a Dequeue instruction. |
| `dequeueRecord` | `String` | Form, Optional | Whether to record both legs of a call when executing a Dequeue instruction or which leg to record. |
| `dequeueTimeout` | `Integer` | Form, Optional | Timeout for call when executing a Dequeue instruction. |
| `dequeueTo` | `String` | Form, Optional | The Contact URI of the worker when executing a Dequeue instruction. Can be the URI of the Twilio Client, the SIP URI for Programmable SIP, or the [E.164](https://www.twilio.com/docs/glossary/what-e164) formatted phone number, depending on the destination. |
| `dequeueStatusCallbackUrl` | `String` | Form, Optional | The Callback URL for completed call event when executing a Dequeue instruction. |
| `callFrom` | `String` | Form, Optional | The Caller ID of the outbound call when executing a Call instruction. |
| `callRecord` | `String` | Form, Optional | Whether to record both legs of a call when executing a Call instruction or which leg to record. |
| `callTimeout` | `Integer` | Form, Optional | Timeout for call when executing a Call instruction. |
| `callTo` | `String` | Form, Optional | The Contact URI of the worker when executing a Call instruction.  Can be the URI of the Twilio Client, the SIP URI for Programmable SIP, or the [E.164](https://www.twilio.com/docs/glossary/what-e164) formatted phone number, depending on the destination. |
| `callUrl` | `String` | Form, Optional | TwiML URI executed on answering the worker's leg as a result of the Call instruction. |
| `callStatusCallbackUrl` | `String` | Form, Optional | The URL to call  for the completed call event when executing a Call instruction. |
| `callAccept` | `Boolean` | Form, Optional | Whether to accept a reservation when executing a Call instruction. |
| `redirectCallSid` | `String` | Form, Optional | The Call SID of the call parked in the queue when executing a Redirect instruction.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^CA[0-9a-fA-F]{32}$` |
| `redirectAccept` | `Boolean` | Form, Optional | Whether the reservation should be accepted when executing a Redirect instruction. |
| `redirectUrl` | `String` | Form, Optional | TwiML URI to redirect the call to when executing the Redirect instruction. |
| `to` | `String` | Form, Optional | The Contact URI of the worker when executing a Conference instruction. Can be the URI of the Twilio Client, the SIP URI for Programmable SIP, or the [E.164](https://www.twilio.com/docs/glossary/what-e164) formatted phone number, depending on the destination. |
| `from` | `String` | Form, Optional | The Caller ID of the call to the worker when executing a Conference instruction. |
| `statusCallback` | `String` | Form, Optional | The URL we should call using the `status_callback_method` to send status information to your application. |
| `statusCallbackMethod` | [`ConfigurationWebhookMethod`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `status_callback`. Can be: `POST` or `GET` and the default is `POST`. |
| `statusCallbackEvent` | [`List<TaskReservationCallStatus>`](../../doc/models/task-reservation-call-status.md) | Form, Optional | The call progress events that we will send to `status_callback`. Can be: `initiated`, `ringing`, `answered`, or `completed`. |
| `timeout` | `Integer` | Form, Optional | Timeout for call when executing a Conference instruction. |
| `record` | `Boolean` | Form, Optional | Whether to record the participant and their conferences, including the time between conferences. The default is `false`. |
| `muted` | `Boolean` | Form, Optional | Whether the agent is muted in the conference. The default is `false`. |
| `beep` | `String` | Form, Optional | Whether to play a notification beep when the participant joins or when to play a beep. Can be: `true`, `false`, `onEnter`, or `onExit`. The default value is `true`. |
| `startConferenceOnEnter` | `Boolean` | Form, Optional | Whether to start the conference when the participant joins, if it has not already started. The default is `true`. If `false` and the conference has not started, the participant is muted and hears background music until another participant starts the conference. |
| `endConferenceOnExit` | `Boolean` | Form, Optional | Whether to end the conference when the agent leaves. |
| `waitUrl` | `String` | Form, Optional | The URL we should call using the `wait_method` for the music to play while participants are waiting for the conference to start. The default value is the URL of our standard hold music. [Learn more about hold music](https://www.twilio.com/labs/twimlets/holdmusic). |
| `waitMethod` | [`ConfigurationWebhookMethod`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `wait_url`. Can be `GET` or `POST` and the default is `POST`. When using a static audio file, this should be `GET` so that we can cache the file. |
| `earlyMedia` | `Boolean` | Form, Optional | Whether to allow an agent to hear the state of the outbound call, including ringing or disconnect messages. The default is `true`. |
| `maxParticipants` | `Integer` | Form, Optional | The maximum number of participants in the conference. Can be a positive integer from `2` to `250`. The default value is `250`. |
| `conferenceStatusCallback` | `String` | Form, Optional | The URL we should call using the `conference_status_callback_method` when the conference events in `conference_status_callback_event` occur. Only the value set by the first participant to join the conference is used. Subsequent `conference_status_callback` values are ignored. |
| `conferenceStatusCallbackMethod` | [`ConfigurationWebhookMethod`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `conference_status_callback`. Can be: `GET` or `POST` and defaults to `POST`. |
| `conferenceStatusCallbackEvent` | [`List<TaskReservationConferenceEvent>`](../../doc/models/task-reservation-conference-event.md) | Form, Optional | The conference status events that we will send to `conference_status_callback`. Can be: `start`, `end`, `join`, `leave`, `mute`, `hold`, `speaker`. |
| `conferenceRecord` | `String` | Form, Optional | Whether to record the conference the participant is joining or when to record the conference. Can be: `true`, `false`, `record-from-start`, and `do-not-record`. The default value is `false`. |
| `conferenceTrim` | `String` | Form, Optional | How to trim the leading and trailing silence from your recorded conference audio files. Can be: `trim-silence` or `do-not-trim` and defaults to `trim-silence`. |
| `recordingChannels` | `String` | Form, Optional | The recording channels for the final recording. Can be: `mono` or `dual` and the default is `mono`. |
| `recordingStatusCallback` | `String` | Form, Optional | The URL that we should call using the `recording_status_callback_method` when the recording status changes. |
| `recordingStatusCallbackMethod` | [`ConfigurationWebhookMethod`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use when we call `recording_status_callback`. Can be: `GET` or `POST` and defaults to `POST`. |
| `conferenceRecordingStatusCallback` | `String` | Form, Optional | The URL we should call using the `conference_recording_status_callback_method` when the conference recording is available. |
| `conferenceRecordingStatusCallbackMethod` | [`ConfigurationWebhookMethod`](../../doc/models/configuration-webhook-method.md) | Form, Optional | The HTTP method we should use to call `conference_recording_status_callback`. Can be: `GET` or `POST` and defaults to `POST`. |
| `region` | `String` | Form, Optional | The [region](https://support.twilio.com/hc/en-us/articles/223132167-How-global-low-latency-routing-and-region-selection-work-for-conferences-and-Client-calls) where we should mix the recorded audio. Can be:`us1`, `us2`, `ie1`, `de1`, `sg1`, `br1`, `au1`, or `jp1`. |
| `sipAuthUsername` | `String` | Form, Optional | The SIP username used for authentication. |
| `sipAuthPassword` | `String` | Form, Optional | The SIP password for authentication. |
| `dequeueStatusCallbackEvent` | `List<String>` | Form, Optional | The Call progress events sent via webhooks as a result of a Dequeue instruction. |
| `postWorkActivitySid` | `String` | Form, Optional | The new worker activity SID after executing a Conference instruction.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WA[0-9a-fA-F]{32}$` |
| `supervisorMode` | [`TaskReservationSupervisorMode`](../../doc/models/task-reservation-supervisor-mode.md) | Form, Optional | - |
| `supervisor` | `String` | Form, Optional | The Supervisor SID/URI when executing the Supervise instruction. |
| `endConferenceOnCustomerExit` | `Boolean` | Form, Optional | Whether to end the conference when the customer leaves. |
| `beepOnCustomerEntrance` | `Boolean` | Form, Optional | Whether to play a notification beep when the customer joins. |
| `jitterBufferSize` | `String` | Form, Optional | The jitter buffer size for conference. Can be: `small`, `medium`, `large`, `off`. |

## Server

`Server.DEFAULT4`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TaskReservation`](../../doc/models/task-reservation.md).

## Example Usage

```java
String workspaceSid = "WorkspaceSid0";
String taskSid = "TaskSid8";
String sid = "Sid8";
TaskReservationStatus reservationStatus = TaskReservationStatus.ACCEPTED;
String instruction = "supervise";
TaskReservationSupervisorMode supervisorMode = TaskReservationSupervisorMode.MONITOR;
String supervisor = "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa";

taskrouterV1TaskReservationApi.updateTaskReservationAsync(workspaceSid, taskSid, sid, null, reservationStatus, null, instruction, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, null, supervisorMode, supervisor, null, null, null).thenAccept(result -> {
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
  "date_created": "2014-05-14T10:50:02Z",
  "date_updated": "2014-05-15T16:03:42Z",
  "links": {
    "task": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "worker": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Workers/WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "workspace": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
  },
  "reservation_status": "accepted",
  "sid": "WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "task_sid": "WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "url": "https://taskrouter.twilio.com/v1/Workspaces/WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Tasks/WTaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/Reservations/WRaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "worker_name": "Doug",
  "worker_sid": "WKaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "workspace_sid": "WSaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
}
```

