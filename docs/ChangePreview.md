

# ChangePreview

The answer without ``commit: true`` when the change reaches outside Cleanlist: nothing was changed or sent.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**committed** | **Boolean** | Always false: nothing ran. |  |
|**action** | **String** | The action held back, e.g. tasks.complete or inbox.reply. |  |
|**preview** | [**ChangePreviewDetails**](ChangePreviewDetails.md) | What it would do. |  |



