

# EnrichListRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**listId** | **String** | The lead list to enrich in bulk. Every lead in the list runs through the provider waterfall. Must be non-empty and accessible to your API key. |  |
|**scope** | [**ScopeEnum**](#ScopeEnum) | Enrichment scope per lead. &#39;partial&#39; &#x3D; email + LinkedIn + title + company (1 credit); &#39;phone-only&#39; &#x3D; phone only (10 credits); &#39;full&#39; &#x3D; email AND phone (11 credits). |  [optional] |
|**quoteId** | **String** | Required. Obtain via POST /credits/estimate first (bound to this list_id + scope + lead count). Bulk spend must be pre-approved; cost is capped at the quote&#39;s max_credits. |  |
|**leadIds** | **List&lt;String&gt;** |  |  [optional] |
|**phoneWaterfall** | [**PhoneWaterfallEnum**](#PhoneWaterfallEnum) |  |  [optional] |
|**recordsOnly** | **Boolean** | Use your monthly records only, never credits, even with Premium sources on. Anyone our own data doesn&#39;t have comes back not found, and so does anyone past your records allowance. Holds 0 credits and skips the phone line type check. Columns set to run automatically on the list still run and charge as usual. Needs a plan with monthly records. A quote must be estimated with the same value. |  [optional] |



## Enum: ScopeEnum

| Name | Value |
|---- | -----|
| PARTIAL | &quot;partial&quot; |
| FULL | &quot;full&quot; |
| PHONE_ONLY | &quot;phone-only&quot; |



## Enum: PhoneWaterfallEnum

| Name | Value |
|---- | -----|
| STANDARD | &quot;standard&quot; |
| GB | &quot;gb&quot; |



