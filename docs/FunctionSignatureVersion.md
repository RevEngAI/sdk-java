

# FunctionSignatureVersion


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**sourceAnalysisId** | **Long** | ID of the analysis the source function belongs to, when it could be resolved. |  [optional] |
|**updatedAt** | **OffsetDateTime** | When this version was written. Absent on a version that predates the recorded history. |  [optional] |
|**updatedBy** | **HistoryActor** | Who wrote this version. Absent on a version that predates the recorded history. |  [optional] |
|**value** | **FunctionSignatureEntry** | The signature as it stood in this version. |  |



