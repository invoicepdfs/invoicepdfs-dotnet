# InvoicePDFs.Model.DocumentOutputOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Format** | **string** | &#x60;pdf&#x60; for a plain PDF. &#x60;facturx_pdf&#x60; embeds the EN 16931 CII XML in a PDF/A-3 (Factur-X / ZUGFeRD); only invoices and credit notes can be hybrid, and the document must pass the e-invoicing rules. | [optional] [default to FormatEnum.Pdf]
**Delivery** | **string** | &#x60;url&#x60; answers with JSON carrying a signed &#x60;download_url&#x60;. &#x60;binary&#x60; answers with the PDF bytes themselves; it cannot be combined with &#x60;async&#x60; mode. | [optional] [default to DeliveryEnum.Url]
**Mode** | **string** | &#x60;sync&#x60; renders inside the request and answers with the finished document. &#x60;async&#x60; returns &#x60;202&#x60; with a &#x60;queued&#x60; render a worker picks up; follow it with &#x60;GET /renders/{id}&#x60;. Use it for bursts — rendering is CPU-bound, so a hundred at once queue behind each other whichever mode you ask for, and only one of the two holds a connection open while they do. | [optional] [default to ModeEnum.Sync]
**ExpiresIn** | **int** | How long the render stays downloadable, in seconds (1 minute to 7 days). It is also the lifetime of the signature in &#x60;download_url&#x60;, which is why it is bounded: an unbounded value meant an unbounded grant. A value below the floor used to be accepted and produced a render that had already expired. | [optional] [default to 3600]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

