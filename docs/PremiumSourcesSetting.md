

# PremiumSourcesSetting

Premium sources: the paid providers an enrichment asks for what CluGTM data doesn't have.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**taskId** | **String** |  |  [optional] |
|**timestampMs** | **Integer** |  |  [optional] |
|**agentInstructions** | **String** |  |  [optional] |
|**usage** | **String** |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**available** | **Boolean** | Whether this workspace&#39;s plan has the setting. False: the paid providers run on credits already, and the rest is null. |  |
|**enabled** | **Boolean** |  |  [optional] |
|**monthlyCap** | **Integer** |  |  [optional] |
|**spentThisMonth** | **Integer** |  |  [optional] |
|**resetsAt** | **OffsetDateTime** |  |  [optional] |
|**creditsPerEmail** | **Integer** | Charged per email they find. |  |
|**creditsPerPhone** | **Integer** | Charged per phone they find. |  |



