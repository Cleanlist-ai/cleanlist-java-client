

# PeopleSearchResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**taskId** | **String** |  |  [optional] |
|**timestampMs** | **Integer** |  |  [optional] |
|**agentInstructions** | **String** |  |  [optional] |
|**usage** | **String** |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**entityKind** | [**EntityKindEnum**](#EntityKindEnum) |  |  [optional] |
|**searchHandoff** | [**SearchHandoff**](SearchHandoff.md) |  |  [optional] |
|**cohort** | [**CohortSummary**](CohortSummary.md) |  |  [optional] |
|**presentation** | [**SearchPresentation**](SearchPresentation.md) |  |  [optional] |
|**criteriaApplied** | **Object** |  |  [optional] |
|**companyCriteriaApplied** | **Object** |  |  [optional] |
|**route** | **Object** |  |  [optional] |
|**warnings** | **List&lt;String&gt;** |  |  [optional] |
|**exclusionsApplied** | **Map&lt;String, Integer&gt;** |  |  [optional] |
|**results** | [**List&lt;PeopleSearchResultRow&gt;**](PeopleSearchResultRow.md) |  |  |
|**total** | **Integer** |  |  |
|**cursor** | **String** |  |  [optional] |
|**creditsCharged** | **BigDecimal** | Credits this page cost: the org&#39;s per-row search price if it has one, plus the credits a page past the records allowance costs. |  |
|**searchMeter** | **List&lt;Object&gt;** |  |  [optional] |
|**truncationWarning** | **String** |  |  [optional] |



## Enum: EntityKindEnum

| Name | Value |
|---- | -----|
| PERSON | &quot;person&quot; |



