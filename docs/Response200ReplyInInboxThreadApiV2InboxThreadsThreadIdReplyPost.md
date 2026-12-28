

# Response200ReplyInInboxThreadApiV2InboxThreadsThreadIdReplyPost


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The conversation&#39;s id. |  |
|**sequenceId** | **String** | The sequence it came from. |  |
|**name** | **String** | The lead&#39;s name. |  |
|**email** | **String** | The lead&#39;s email. |  |
|**channel** | **String** | How it is answered: email or linkedin. |  |
|**company** | **String** | The lead&#39;s company. |  |
|**subject** | **String** | The conversation&#39;s subject. |  |
|**text** | **String** | The latest message&#39;s text. |  |
|**lastMessageAt** | **String** |  |  |
|**needsReply** | **Boolean** | True while the lead waits on a reply. |  |
|**label** | **String** |  |  |
|**messages** | **List&lt;Object&gt;** | The conversation in order: {direction, body, at}, a reply&#39;s with its label. |  |
|**enrollmentId** | **String** |  |  |
|**mailboxId** | **String** |  |  |
|**leadId** | **String** |  |  |
|**senderEmail** | **String** |  |  |
|**assigneeUserId** | **String** |  |  |
|**snoozedUntil** | **String** |  |  |
|**archivedAt** | **String** |  |  |
|**committed** | **Boolean** | Always false: nothing ran. |  |
|**action** | **String** | The action held back, e.g. tasks.complete or inbox.reply. |  |
|**preview** | [**ChangePreviewDetails**](ChangePreviewDetails.md) | What it would do. |  |



