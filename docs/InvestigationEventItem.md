

# InvestigationEventItem

An event of an investigation's stream. `type` selects the variant and so the shape of `data`.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**actor** | **EventActorBody** |  |  |
|**analysisId** | **Long** | Analysis the event is about. |  [optional] |
|**createdAt** | **OffsetDateTime** |  |  |
|**data** | **AgentRunUpdatedData** |  |  |
|**evidenceId** | **Long** | Evidence the event is about. |  [optional] |
|**seq** | **Long** | Position in the investigation&#39;s event stream. |  |
|**taskId** | **String** | Task the event is about. |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) |  |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| INVESTIGATION_CREATED | &quot;investigation.created&quot; |
| INVESTIGATION_SEVERITY_CHANGED | &quot;investigation.severity_changed&quot; |
| INVESTIGATION_STATUS_CHANGED | &quot;investigation.status_changed&quot; |
| INVESTIGATION_SCOPE_CHANGED | &quot;investigation.scope_changed&quot; |
| INVESTIGATION_CASE_TYPE_CHANGED | &quot;investigation.case_type_changed&quot; |
| INVESTIGATION_NAME_CHANGED | &quot;investigation.name_changed&quot; |
| AGENT_RUN_UPDATED | &quot;agent_run.updated&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



