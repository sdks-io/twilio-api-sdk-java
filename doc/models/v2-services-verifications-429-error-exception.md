
# V2 Services Verifications 429 Error Exception

*This model accepts additional fields of type Object.*

## Structure

`V2ServicesVerifications429ErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `Integer` | Optional | Twilio-specific error code | Integer getCode() | setCode(Integer code) |
| `Message` | `String` | Optional | Error message | String getMessageField() | setMessageField(String messageField) |
| `MoreInfo` | `String` | Optional | Link to Error Code References | String getMoreInfo() | setMoreInfo(String moreInfo) |
| `Status` | `Integer` | Optional | HTTP response status code | Integer getStatus() | setStatus(Integer status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": 0,
  "message": "message0",
  "more_info": "more_info2",
  "status": 178,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

