

# TrialWithMembers


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**createdAt** | **OffsetDateTime** | When the trial was started |  |
|**createdBy** | **Long** | User who started the trial; null once that user is deleted |  |
|**endsAt** | **OffsetDateTime** | When the trial ends for every member |  |
|**members** | **List&lt;TrialMember&gt;** | Current and past members, oldest membership first |  |
|**name** | **String** | Name of the deal the trial is for |  |
|**tier** | [**TierEnum**](#TierEnum) | Tier every member is given |  |
|**trialId** | **String** | Trial ID |  |



## Enum: TierEnum

| Name | Value |
|---- | -----|
| ENTHUSIAST | &quot;ENTHUSIAST&quot; |
| REVERSER | &quot;REVERSER&quot; |
| BUG_HUNTER | &quot;BUG_HUNTER&quot; |
| MALWARE_ANALYST | &quot;MALWARE_ANALYST&quot; |
| SECURITY_RESEARCHER | &quot;SECURITY_RESEARCHER&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



