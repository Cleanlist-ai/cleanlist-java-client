

# PremiumSourcesOffer

What opens the paid providers a finished run skipped.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**reason** | [**ReasonEnum**](#ReasonEnum) | Why they won&#39;t run now: &#x60;turned_off&#x60; (the workspace has Premium sources off) or &#x60;monthly_cap&#x60; (what&#39;s left of the month&#39;s cap can&#39;t pay the lookup). |  |
|**creditsPerEmail** | **Integer** | Charged per email they find. |  |
|**creditsPerPhone** | **Integer** | Charged per phone they find. |  |
|**enableWith** | **String** | The call that turns them on, or raises the cap. |  |
|**settingsUrl** | **String** | The same setting in the app. |  |



## Enum: ReasonEnum

| Name | Value |
|---- | -----|
| TURNED_OFF | &quot;turned_off&quot; |
| MONTHLY_CAP | &quot;monthly_cap&quot; |



