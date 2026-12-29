

# EvidenceBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**addedAt** | **OffsetDateTime** |  |  |
|**analysisId** | **Long** | The analysis held. Set for an analysis. |  [optional] |
|**canExtract** | **Boolean** | Whether the file is an archive that can be extracted into its files. Describes the file only, not the reader&#39;s access. Set whenever the evidence holds a file. |  [optional] |
|**canSandboxAnalyse** | **Boolean** | Whether the file&#39;s format can be run in the Windows sandbox. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. |  [optional] |
|**canStaticAnalyse** | **Boolean** | Whether the file&#39;s format can be statically analysed. Describes the file only, not the reader&#39;s plan or access. Set for a file in the evidence list that is not being read as an analysis. |  [optional] |
|**evidenceId** | **Long** |  |  |
|**evidenceType** | [**EvidenceTypeEnum**](#EvidenceTypeEnum) |  |  |
|**extractionStatus** | [**ExtractionStatusEnum**](#ExtractionStatusEnum) | How the latest extraction of the archive went: EXTRACTING while it runs, EXTRACTED once its files are added, or why it stopped: PASSWORD_REQUIRED (no password opened it), UNSUPPORTED (not an archive that can be read), TOO_LARGE (over 500 files, a file over the evidence size limit, or too large once unpacked), each adding no files, or FAILED, which may have added some. Set once the archive has started extracting. |  [optional] |
|**mime** | **String** | Media type of the file. Set whenever the evidence holds a file. |  [optional] |
|**name** | **String** | The file&#39;s name when the evidence holds a file, analysed or not: the name it was added under, or the one the owner gave it since. Otherwise the name of the analysis&#39;s binary. |  |
|**parentEvidenceId** | **Long** | The evidence this was derived from, in the same investigation. Set only for derived evidence. |  [optional] |
|**relationKind** | [**RelationKindEnum**](#RelationKindEnum) | How it was derived from its parent. Set whenever parent_evidence_id is. |  [optional] |
|**sha256** | **String** | SHA-256 of the file. Set whenever the evidence holds a file. |  [optional] |
|**sizeBytes** | **Long** | Size of the file. Set whenever the evidence holds a file. |  [optional] |



## Enum: EvidenceTypeEnum

| Name | Value |
|---- | -----|
| ANALYSIS | &quot;ANALYSIS&quot; |
| FILE | &quot;FILE&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: ExtractionStatusEnum

| Name | Value |
|---- | -----|
| EXTRACTING | &quot;EXTRACTING&quot; |
| EXTRACTED | &quot;EXTRACTED&quot; |
| PASSWORD_REQUIRED | &quot;PASSWORD_REQUIRED&quot; |
| UNSUPPORTED | &quot;UNSUPPORTED&quot; |
| TOO_LARGE | &quot;TOO_LARGE&quot; |
| FAILED | &quot;FAILED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: RelationKindEnum

| Name | Value |
|---- | -----|
| UNPACKED | &quot;UNPACKED&quot; |
| ARCHIVE_MEMBER | &quot;ARCHIVE_MEMBER&quot; |
| SANDBOX_DROPPED | &quot;SANDBOX_DROPPED&quot; |
| SANDBOX_MEMDUMP | &quot;SANDBOX_MEMDUMP&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



