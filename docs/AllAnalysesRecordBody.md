

# AllAnalysesRecordBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**analysisId** | **Long** | Analysis ID |  |
|**analysisScope** | [**AnalysisScopeEnum**](#AnalysisScopeEnum) | Scope of the analysis |  |
|**baseAddress** | **Long** | Binary base address |  |
|**binaryId** | **Long** | Binary ID |  |
|**binaryName** | **String** | Binary filename |  |
|**binarySize** | **Long** | Binary size in bytes |  |
|**creation** | **OffsetDateTime** | When the analysis was created |  |
|**creditCost** | **Long** | Credit units charged for the analysis |  |
|**detectedArchitecture** | **String** | Detected instruction-set architecture; empty when unavailable |  |
|**detectedBinaryFormat** | **String** | Detected binary container format; empty when unavailable |  |
|**detectedBinaryType** | **String** | Detected operating-system platform; empty when unavailable |  |
|**detectedLanguage** | **String** | Detected source language; empty when unavailable |  |
|**functionBoundariesHash** | **String** | Hash of the binary&#39;s provided function boundaries |  |
|**modelId** | **Long** | Model ID |  |
|**modelName** | **String** | Model name |  |
|**modelUpgradeAvailable** | **Boolean** | True when the analysis ran on a model older than the current one, so its owner can re-analyse it on the latest. Describes the analysis, not the caller&#39;s rights — only the owner may act on it |  |
|**sha256Hash** | **String** | SHA-256 hash of the binary |  |
|**status** | **String** | Analysis status |  |
|**suppliedArchitecture** | **String** | User-supplied instruction-set architecture; \&quot;AUTO\&quot; when not overridden |  |
|**suppliedBinaryFormat** | **String** | User-supplied binary container format; \&quot;AUTO\&quot; when not overridden |  |
|**suppliedBinaryType** | **String** | User-supplied operating-system platform; \&quot;AUTO\&quot; when not overridden |  |
|**tags** | **List&lt;AnalysisTagBody&gt;** | Tags associated with the binary |  |
|**teamId** | **Long** | ID of the team the analysis belongs to, or null |  |
|**userId** | **Long** | ID of the user who owns the analysis |  |
|**username** | **String** | Username of the analysis owner |  |



## Enum: AnalysisScopeEnum

| Name | Value |
|---- | -----|
| PUBLIC | &quot;PUBLIC&quot; |
| PRIVATE | &quot;PRIVATE&quot; |
| TEAM | &quot;TEAM&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



