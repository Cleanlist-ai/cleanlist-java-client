

# EnrichPersonRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**leadListId** | **String** | ID of the lead list the enriched contact is written to when the workflow completes. Must be a list your API key can access. |  |
|**email** | **String** |  |  [optional] |
|**linkedinUrl** | **String** |  |  [optional] |
|**phone** | **String** |  |  [optional] |
|**firstName** | **String** |  |  [optional] |
|**lastName** | **String** |  |  [optional] |
|**companyName** | **String** |  |  [optional] |
|**domain** | **String** |  |  [optional] |
|**personId** | **UUID** |  |  [optional] |
|**crmRecordId** | **String** |  |  [optional] |
|**enrichmentType** | [**EnrichmentTypeEnum**](#EnrichmentTypeEnum) |  |  [optional] |
|**includePhone** | **Boolean** | Legacy scope toggle, kept for back-compat. false → &#39;partial&#39;, true → &#39;phone_only&#39;. Ignored when enrichment_type is set. |  [optional] |
|**quoteId** | **String** |  |  [optional] |
|**phoneWaterfall** | [**PhoneWaterfallEnum**](#PhoneWaterfallEnum) |  |  [optional] |
|**recordsOnly** | **Boolean** | Use your monthly records only, never credits, even with Premium sources on. Anyone our own data doesn&#39;t have comes back not found, and so does anyone past your records allowance. Holds 0 credits and skips the phone line type check. Columns set to run automatically on the list still run and charge as usual. Needs a plan with monthly records. A quote must be estimated with the same value. |  [optional] |



## Enum: EnrichmentTypeEnum

| Name | Value |
|---- | -----|
| PARTIAL | &quot;partial&quot; |
| PHONE_ONLY | &quot;phone_only&quot; |
| FULL | &quot;full&quot; |



## Enum: PhoneWaterfallEnum

| Name | Value |
|---- | -----|
| STANDARD | &quot;standard&quot; |
| GB | &quot;gb&quot; |



