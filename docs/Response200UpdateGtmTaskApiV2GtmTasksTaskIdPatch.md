

# Response200UpdateGtmTaskApiV2GtmTasksTaskIdPatch


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The task&#39;s id. |  |
|**sequenceId** | **String** |  |  |
|**crm** | **String** |  |  |
|**enrollmentId** | **String** |  |  |
|**leadId** | **String** |  |  |
|**name** | **String** | The task&#39;s name. |  |
|**person** | **String** | The person&#39;s name. |  |
|**company** | **String** | The person&#39;s company. |  |
|**email** | **String** | The person&#39;s email. |  |
|**type** | **String** | Call, Manual or Reply. |  |
|**status** | **String** | open, completed or expired. |  |
|**priority** | **String** | High, Medium or Low. |  |
|**dueDate** | **String** |  |  |
|**time24** | **String** |  |  |
|**assigneeUserId** | **String** |  |  |
|**outcome** | **String** | The call outcome, once completed. |  |
|**notes** | **String** | Notes saved on the task. |  |
|**completedAt** | **String** |  |  |
|**createdAt** | **String** |  |  |
|**blockedReason** | **String** | Why it can&#39;t be worked now; empty if it can. |  |
|**actionable** | **Boolean** | True when nothing blocks the task. |  |
|**threadId** | **String** |  |  |
|**committed** | **Boolean** | Always false: nothing ran. |  |
|**action** | **String** | The action held back, e.g. tasks.complete or inbox.reply. |  |
|**preview** | [**ChangePreviewDetails**](ChangePreviewDetails.md) | What it would do. |  |



