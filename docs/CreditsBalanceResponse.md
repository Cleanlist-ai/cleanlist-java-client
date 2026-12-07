

# CreditsBalanceResponse

The balance, and on an AppSumo deal when its monthly credits next refill and how many of the balance expire then, so an agent can plan spend around the refill.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**taskId** | **String** |  |  [optional] |
|**timestampMs** | **Integer** |  |  [optional] |
|**agentInstructions** | **String** |  |  [optional] |
|**usage** | **String** |  |  [optional] |
|**message** | **String** |  |  [optional] |
|**organizationId** | **String** | Organization whose credit wallet this balance belongs to. |  |
|**credits** | **Integer** | Current spendable credit balance for the organization (&#x60;organizations.credits_count&#x60;). Whole credits; never negative. |  |
|**monthlyCredits** | **Integer** |  |  [optional] |
|**nextRefillAt** | **OffsetDateTime** |  |  [optional] |
|**creditsExpiringAtRefill** | **Integer** |  |  [optional] |



