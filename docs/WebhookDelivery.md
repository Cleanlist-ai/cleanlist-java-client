

# WebhookDelivery

One delivery attempt. The v1 route's ``PublicWebhookDeliveryResponse``, restated for the doc: ``public_api`` imports this package while it loads, so it can't be imported here.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The delivery attempt&#39;s id. |  |
|**webhookId** | **String** | The subscription the event went to. |  |
|**workflowId** | **String** | The run or event id the delivery is for. |  |
|**eventType** | **String** | The event delivered. |  |
|**attemptNumber** | **Integer** | 1 for the first try, then each retry. |  |
|**status** | **String** | delivered or failed. |  |
|**responseStatusCode** | **Integer** |  |  [optional] |
|**errorMessage** | **String** |  |  [optional] |
|**durationMs** | **Integer** |  |  [optional] |
|**createdAt** | **OffsetDateTime** | When the attempt was made. |  |



