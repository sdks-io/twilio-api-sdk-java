
# Workflow Statistics

*This model accepts additional fields of type Object.*

## Structure

`WorkflowStatistics`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountSid` | `String` | Optional | The SID of the [Account](https://www.twilio.com/docs/iam/api/account) that created the Workflow resource.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^AC[0-9a-fA-F]{32}$` | String getAccountSid() | setAccountSid(String accountSid) |
| `Cumulative` | `Object` | Optional | An object that contains the cumulative statistics for the Workflow. | Object getCumulative() | setCumulative(Object cumulative) |
| `Realtime` | `Object` | Optional | An object that contains the real-time statistics for the Workflow. | Object getRealtime() | setRealtime(Object realtime) |
| `WorkflowSid` | `String` | Optional | Returns the list of Tasks that are being controlled by the Workflow with the specified SID value.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WW[0-9a-fA-F]{32}$` | String getWorkflowSid() | setWorkflowSid(String workflowSid) |
| `WorkspaceSid` | `String` | Optional | The SID of the Workspace that contains the Workflow.<br><br>**Constraints**: *Minimum Length*: `34`, *Maximum Length*: `34`, *Pattern*: `^WS[0-9a-fA-F]{32}$` | String getWorkspaceSid() | setWorkspaceSid(String workspaceSid) |
| `Url` | `String` | Optional | The absolute URL of the Workflow statistics resource. | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "account_sid": "account_sid2",
  "cumulative": {
    "key1": "val1",
    "key2": "val2"
  },
  "realtime": {
    "key1": "val1",
    "key2": "val2"
  },
  "workflow_sid": "workflow_sid6",
  "workspace_sid": "workspace_sid4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

