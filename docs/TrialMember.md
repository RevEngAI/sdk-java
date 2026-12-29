

# TrialMember


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**endReason** | [**EndReasonEnum**](#EndReasonEnum) | Why the membership ended: the trial expired, a superadmin removed the user, or a paid Stripe subscription superseded it; null while it is active |  |
|**endedAt** | **OffsetDateTime** | When the membership ended; null while it is active |  |
|**firstName** | **String** | Member&#39;s first name |  |
|**joinedAt** | **OffsetDateTime** | When the user joined the trial |  |
|**lastName** | **String** | Member&#39;s last name |  |
|**userId** | **Long** | Member&#39;s user ID |  |
|**username** | **String** | Member&#39;s username |  |



## Enum: EndReasonEnum

| Name | Value |
|---- | -----|
| EXPIRED | &quot;expired&quot; |
| REMOVED | &quot;removed&quot; |
| SUPERSEDED | &quot;superseded&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



