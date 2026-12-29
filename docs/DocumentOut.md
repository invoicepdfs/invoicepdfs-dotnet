# InvoicePDFs.Model.DocumentOut

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**DocumentType** | **string** |  | 
**Number** | **string** |  | 
**Status** | **DocumentStatus** |  | 
**IssueDate** | **DateOnly** |  | 
**DueDate** | **DateOnly** |  | [optional] 
**Currency** | **string** |  | 
**Locale** | **string** |  | [optional] 
**BusinessProfileId** | **string** |  | 
**CustomerId** | **string** |  | 
**SourceDocumentId** | **string** |  | [optional] 
**Reason** | **string** |  | [optional] 
**TemplateId** | **string** | The design it prints with. | 
**TemplateVersion** | **int?** |  | [optional] 
**Data** | **Dictionary&lt;string, Object&gt;** |  | 
**Totals** | [**InvoiceTotalsOut**](InvoiceTotalsOut.md) |  | 
**CreatedAt** | **string** |  | 
**UpdatedAt** | **string** |  | 
**FinalizedAt** | **string** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

