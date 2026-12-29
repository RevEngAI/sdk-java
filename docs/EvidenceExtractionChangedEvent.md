

# EvidenceExtractionChangedEvent


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**actor** | **EventActorBody** |  |  |
|**analysisId** | **Long** | Analysis the event is about. |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**data** | **EvidenceExtractionChangedData** |  |  |
|**evidenceId** | **Long** | Evidence the event is about. |  [optional] |
|**seq** | **Long** | Position in the investigation&#39;s event stream. |  |
|**taskId** | **String** | Task the event is about. |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| EVIDENCE_EXTRACTION_CHANGED | &quot;evidence.extraction_changed&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



