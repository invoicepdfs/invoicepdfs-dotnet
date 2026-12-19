# InvoicePDFs.Model.TaxRatePatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The tax name a document line takes from this rate unless the line gives its own, such as &#x60;UK VAT 20%&#x60;. | [optional] 
**Rate** | **string** | The rate as a percent in a decimal string: &#x60;20&#x60; is 20% and &#x60;8.375&#x60; is 8.375%, never &#x60;0.2&#x60;. Must be a finite number, zero or more, or it is refused with 422 here, by the same rule a document&#39;s calculation applies. A line that states its own rate uses that instead. | [optional] 
**Inclusive** | **bool** | Whether the rate is already inside the unit price (true) or added on top of it (false). A line that states its own rate decides this itself. | [optional] 
**Jurisdiction** | **string** |  | [optional] 
**IsActive** | **bool** | false retires the rate: a document line that references it is then refused with 409. Documents already stored are unaffected. | [optional] 
**Category** | [**TaxCategory**](TaxCategory.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

