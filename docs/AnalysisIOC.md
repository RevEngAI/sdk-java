

# AnalysisIOC


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**description** | **String** | What the indicator means |  |
|**functionId** | **Long** | ID of the function it was found in. Null when the source does not resolve to one. |  |
|**functionName** | **String** | Name of the function it was found in. Null when the source does not resolve to one. |  |
|**id** | **Long** | ID of the indicator |  |
|**source** | **String** | Where in the binary it was found, usually a hex address. Null when none was recorded. |  |
|**sourceType** | [**SourceTypeEnum**](#SourceTypeEnum) | Whether the report-analysis agent found the indicator or a user added it |  |
|**type** | **String** | Indicator type |  |
|**value** | **String** | The indicator itself |  |



## Enum: SourceTypeEnum

| Name | Value |
|---- | -----|
| REPORT_ANALYSIS | &quot;REPORT_ANALYSIS&quot; |
| USER | &quot;USER&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



