

# CrmSyncRead

What the latest CRM sync did with this person.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**provider** | **String** | &#x60;hubspot&#x60;, &#x60;salesforce&#x60;, ... |  |
|**outcome** | [**OutcomeEnum**](#OutcomeEnum) | &#x60;updated&#x60;: their record was found. &#x60;created&#x60;: a new record was added. &#x60;held&#x60;: nothing was written, they may be in the CRM already; answer with POST /migrate/crm/match. &#x60;skipped&#x60; / &#x60;failed&#x60;: see &#x60;reason&#x60;. |  |
|**recordId** | **String** |  |  [optional] |
|**reason** | **String** |  |  [optional] |
|**possibleMatches** | [**List&lt;CrmPossibleMatch&gt;**](CrmPossibleMatch.md) | On &#x60;held&#x60;: the records to choose from. |  [optional] |
|**syncedAt** | **OffsetDateTime** | When this sync ran. |  |



## Enum: OutcomeEnum

| Name | Value |
|---- | -----|
| UPDATED | &quot;updated&quot; |
| CREATED | &quot;created&quot; |
| HELD | &quot;held&quot; |
| SKIPPED | &quot;skipped&quot; |
| FAILED | &quot;failed&quot; |



