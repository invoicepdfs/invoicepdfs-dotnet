# InvoicePDFs.Model.BatchItemInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ExternalId** | **string** |  | [optional] 
**DocumentType** | **string** |  | [optional] [default to DocumentTypeEnum.Invoice]
**Data** | **Dictionary&lt;string, Object&gt;** | The whole document inline, the same object &#x60;data&#x60; is when rendering one document: &#x60;invoice_number&#x60;, &#x60;issue_date&#x60;, &#x60;currency&#x60;, the &#x60;seller&#x60; and &#x60;buyer&#x60;, and &#x60;line_items&#x60;. Checked when the batch is submitted; an invalid item refuses the whole batch with 422. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

