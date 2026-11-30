

# EvidenceBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**addedAt** | **OffsetDateTime** |  |  |
|**analysisId** | **Long** | The analysis held. Set for an analysis. |  [optional] |
|**canSandboxAnalyse** | **Boolean** | Whether the file&#39;s format can be run in the Windows sandbox. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. |  [optional] |
|**canStaticAnalyse** | **Boolean** | Whether the file&#39;s format can be statically analysed. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. |  [optional] |
|**evidenceId** | **Long** |  |  |
|**evidenceType** | [**EvidenceTypeEnum**](#EvidenceTypeEnum) |  |  |
|**mime** | **String** | Media type of the file. Set whenever the evidence holds a file. |  [optional] |
|**name** | **String** | The name a file was added under, which it keeps once analysed, or else the binary&#39;s name for an analysis. |  |
|**sha256** | **String** | SHA-256 of the file. Set whenever the evidence holds a file. |  [optional] |
|**sizeBytes** | **Long** | Size of the file. Set whenever the evidence holds a file. |  [optional] |



## Enum: EvidenceTypeEnum

| Name | Value |
|---- | -----|
| ANALYSIS | &quot;ANALYSIS&quot; |
| FILE | &quot;FILE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



