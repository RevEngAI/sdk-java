

# ListedTeam


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**membersCount** | **Long** | Number of users in the team. Returned only to platform administrators listing all teams. |  [optional] |
|**organisationId** | **Long** | Organisation this team belongs to, if any |  [optional] |
|**plan** | [**PlanEnum**](#PlanEnum) |  |  |
|**teamId** | **Long** |  |  |
|**teamName** | **String** |  |  |



## Enum: PlanEnum

| Name | Value |
|---- | -----|
| FREE | &quot;Free&quot; |
| INDIVIDUAL | &quot;Individual&quot; |
| TESTER | &quot;Tester&quot; |
| ORGANISATION | &quot;Organisation&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



