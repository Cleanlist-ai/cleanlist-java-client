

# BatchPeopleLookupRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**items** | **List&lt;Object&gt;** | Up to 1,000 people, each &#x60;{email}&#x60;, &#x60;{linkedin_url}&#x60; or &#x60;{first_name, last_name, domain}&#x60; (extra known keys help the match). &#x60;crm_record_id&#x60;: This person&#39;s HubSpot contact id, or Salesforce contact or lead id, when you already have one. The CRM sync then updates that record instead of looking for the person or adding a new one. Ids from other CRMs aren&#39;t taken. |  |
|**fields** | [**List&lt;FieldsEnum&gt;**](#List&lt;FieldsEnum&gt;) | What to look up for each row. Every email or phone lookup also resolves the profile; &#x60;profile&#x60; alone looks up the profile only. |  |
|**quoteId** | **String** |  |  [optional] |
|**leadListId** | **String** |  |  [optional] |
|**recordsOnly** | **Boolean** | Use your monthly records only, never credits, even with Premium sources on. Anyone our own data doesn&#39;t have comes back not found, and so does anyone past your records allowance. Holds 0 credits and skips the phone line type check. Columns set to run automatically on the list still run and charge as usual. Needs a plan with monthly records. A quote must be estimated with the same value. &#x60;fields&#x60; must include &#x60;email&#x60; or &#x60;phone&#x60;. |  [optional] |
|**matchDomain** | **Boolean** | Only return a work email at the &#x60;domain&#x60; sent. An email at any other company, a newer or a former employer included, is skipped and never charged or counted as a record, and the search goes on to the next source. A sister domain (acme.de for acme.com) is another domain. Lookups by name and domain alone always work this way. Every row needs &#x60;domain&#x60;. |  [optional] |



## Enum: List&lt;FieldsEnum&gt;

| Name | Value |
|---- | -----|
| EMAIL | &quot;email&quot; |
| PHONE | &quot;phone&quot; |
| PROFILE | &quot;profile&quot; |



