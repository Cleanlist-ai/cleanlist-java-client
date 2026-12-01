

# PostEngagersBody


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**people** | **Object** | People filters engagers must match, as in people search. |  |
|**who** | [**WhoEnum**](#WhoEnum) | \&quot;engagers\&quot;: the people who reacted or commented. \&quot;authors\&quot;: the people who wrote the posts. |  [optional] |
|**authorUrls** | **List&lt;String&gt;** |  |  [optional] |
|**textPhrases** | **List&lt;String&gt;** |  |  [optional] |
|**postedWithinDays** | **Integer** |  |  [optional] |
|**limit** | **Integer** |  |  [optional] |
|**quoteId** | **String** |  |  [optional] |



## Enum: WhoEnum

| Name | Value |
|---- | -----|
| ENGAGERS | &quot;engagers&quot; |
| AUTHORS | &quot;authors&quot; |



