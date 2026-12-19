# InvoicePDFs.Model.NumberingSequenceCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**DocumentType** | **string** | The document type this sequence numbers. A document created without a &#x60;number&#x60; takes its number from the oldest sequence of its type. | [optional] [default to DocumentTypeEnum.Invoice]
**Prefix** | **string** |  | [optional] [default to "INV-"]
**DatePattern** | **string** |  | [optional] [default to "{YYYY}-"]
**Padding** | **int** |  | [optional] [default to 5]
**NextNumber** | **int** |  | [optional] [default to 1]
**Reset** | **string** |  | [optional] [default to ResetEnum.Yearly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

