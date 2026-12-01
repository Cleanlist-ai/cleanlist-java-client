

# ChangePreviewDetails

What a held-back change would do.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**effect** | [**EffectEnum**](#EffectEnum) | send: it can email or message a person; crm_write: it writes to the CRM. |  |
|**summary** | **String** | One sentence naming what the change would do. |  |
|**crm** | **String** |  |  [optional] |
|**toEmail** | **String** |  |  [optional] |
|**fromEmail** | **String** |  |  [optional] |
|**subject** | **String** |  |  [optional] |



## Enum: EffectEnum

| Name | Value |
|---- | -----|
| SEND | &quot;send&quot; |
| CRM_WRITE | &quot;crm_write&quot; |



