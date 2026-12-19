# InvoicePDFs.Model.BatchOutputOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Format** | **string** |  | [optional] [default to FormatEnum.Pdf]
**Combine** | **bool** | Must be false: combining the PDFs into one file is not supported, and true is refused with 422. Each item is its own PDF in the batch&#39;s ZIP. | [optional] [default to false]
**ArchiveFormat** | **string** |  | [optional] [default to ArchiveFormatEnum.Zip]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

