

# EnrichByTaskRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**taskId** | **String** | Task handle from a prior search_people / search_companies / list_leads_in_list call. Org-scoped and time-limited; re-run the search to refresh an expired handle. |  |
|**dataPoints** | **List&lt;String&gt;** | Fields to enrich. Person tasks accept Email, Phone, LinkedIn; company tasks accept Industry, Employees, Revenue, Funding, TechStack, Domain. Must match the task&#39;s entity type. For person cohorts, Email+Phone → &#39;full&#39;, Phone → &#39;phone_only&#39;, else &#39;partial&#39;. |  |
|**entityIds** | **List&lt;String&gt;** |  |  [optional] |
|**leadListId** | **String** |  |  [optional] |
|**quoteId** | **String** |  |  [optional] |
|**phoneWaterfall** | [**PhoneWaterfallEnum**](#PhoneWaterfallEnum) |  |  [optional] |
|**recordsOnly** | **Boolean** | Use your monthly records only, never credits, even with Premium sources on. Anyone our own data doesn&#39;t have comes back not found, and so does anyone past your records allowance. Holds 0 credits and skips the phone line type check. Columns set to run automatically on the list still run and charge as usual. Needs a plan with monthly records. A quote must be estimated with the same value. Person tasks only. |  [optional] |



## Enum: PhoneWaterfallEnum

| Name | Value |
|---- | -----|
| STANDARD | &quot;standard&quot; |
| GB | &quot;gb&quot; |



