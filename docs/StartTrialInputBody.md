

# StartTrialInputBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**endsAt** | **OffsetDateTime** | When the trial ends; must be in the future |  |
|**name** | **String** | Name of the deal the trial is for |  |
|**tier** | [**TierEnum**](#TierEnum) | Tier to give every member |  |
|**userIds** | **Set&lt;Long&gt;** | Users to put in the trial |  |



## Enum: TierEnum

| Name | Value |
|---- | -----|
| ENTHUSIAST | &quot;ENTHUSIAST&quot; |
| REVERSER | &quot;REVERSER&quot; |
| BUG_HUNTER | &quot;BUG_HUNTER&quot; |
| MALWARE_ANALYST | &quot;MALWARE_ANALYST&quot; |
| SECURITY_RESEARCHER | &quot;SECURITY_RESEARCHER&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



