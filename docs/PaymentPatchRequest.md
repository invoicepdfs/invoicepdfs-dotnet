# InvoicePDFs.Model.PaymentPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Amount** | **string** | The amount received, as a decimal string in major units such as &#x60;53.10&#x60;. Its currency is always the invoice&#39;s, so none is sent. | [optional] 
**PaidAt** | **DateTime** | When the payment was received, as an ISO 8601 date-time. Send it in UTC: a UTC offset is dropped rather than converted. | [optional] 
**Method** | **string** |  | [optional] 
**Reference** | **string** |  | [optional] 
**Notes** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

