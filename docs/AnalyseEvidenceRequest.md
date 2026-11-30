

# AnalyseEvidenceRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**analysisScope** | [**AnalysisScopeEnum**](#AnalysisScopeEnum) | Visibility of the new analysis. Defaults to TEAM for an investigation shared with a team, and to PRIVATE otherwise. |  [optional] |
|**operations** | **List&lt;AnalyseEvidenceOperation&gt;** | Operations to run on the file. Leave out static-analysis to only run it in the sandbox. The server always adds an unpack attempt. Each operation&#39;s prerequisites must also be requested. |  |



## Enum: AnalysisScopeEnum

| Name | Value |
|---- | -----|
| PRIVATE | &quot;PRIVATE&quot; |
| PUBLIC | &quot;PUBLIC&quot; |
| TEAM | &quot;TEAM&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



