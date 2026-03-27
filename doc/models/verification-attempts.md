
# Verification Attempts

*This model accepts additional fields of type Object.*

## Structure

`VerificationAttempts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TotalAttempts` | `Integer` | Optional | Total of attempts made according to the provided filters<br><br>**Default**: `0` | Integer getTotalAttempts() | setTotalAttempts(Integer totalAttempts) |
| `TotalConverted` | `Integer` | Optional | Total of  attempts made that were confirmed by the end user, according to the provided filters.<br><br>**Default**: `0` | Integer getTotalConverted() | setTotalConverted(Integer totalConverted) |
| `TotalUnconverted` | `Integer` | Optional | Total of attempts made that were not confirmed by the end user, according to the provided filters.<br><br>**Default**: `0` | Integer getTotalUnconverted() | setTotalUnconverted(Integer totalUnconverted) |
| `ConversionRatePercentage` | `String` | Optional | Percentage of the confirmed messages over the total, defined by (total_converted/total_attempts)*100. | String getConversionRatePercentage() | setConversionRatePercentage(String conversionRatePercentage) |
| `Url` | `String` | Optional | - | String getUrl() | setUrl(String url) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "total_attempts": 0,
  "total_converted": 0,
  "total_unconverted": 0,
  "conversion_rate_percentage": "conversion_rate_percentage2",
  "url": "url6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

