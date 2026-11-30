

# RegisterUserInputBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**captchaToken** | **String** | Google reCAPTCHA token. Required when the deployment has reCAPTCHA enabled; ignored otherwise. |  [optional] |
|**email** | **String** | Email address |  |
|**firstName** | **String** | First name |  |
|**inviteCode** | **String** | Invite code from the registration email |  [optional] |
|**lastName** | **String** | Last name |  |
|**password** | **String** | Password (minimum 10 characters) |  |
|**profile** | **RegistrationProfile** | Marketing profile pushed to the CRM. Ignored when the deployment has no CRM configured. |  [optional] |
|**username** | **String** | Username |  |



