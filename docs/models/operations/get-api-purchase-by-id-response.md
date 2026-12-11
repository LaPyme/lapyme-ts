# GetApiPurchaseByIdResponse

## Example Usage

```typescript
import { GetApiPurchaseByIdResponse } from "lapyme/models/operations";

let value: GetApiPurchaseByIdResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [],
  },
  result: {
    requestId: "<id>",
    data: {
      installments: [],
      nextOpenInstallment: {
        dueDate: new Date("2024-11-19"),
        openAmount: 92845,
      },
      overdueOpenTotal: 381901,
      balanceAboveSchedule: 888364,
      object: "purchase",
      id: "ca84fd73-892c-4bb8-addb-48c44cdd17ab",
      tags: [
        {
          object: "tag",
          id: "75a399b6-0212-4a82-9b75-ca998fb65f13",
          scope: "purchase_order",
          name: "<value>",
          slug: "<value>",
          color: "teal",
          description: "huzzah heavenly until by t-shirt geez however",
          archivedAt: new Date("2026-12-06T07:31:36.084Z"),
          createdAt: new Date("2026-08-04T02:33:18.776Z"),
          updatedAt: new Date("2026-03-09T19:55:25.442Z"),
        },
      ],
      voucherType: "<value>",
      importDocumentRole: "commercial_invoice",
      importSourcePurchaseId: "f96634ea-b7d0-49b4-9ff6-962e55fee442",
      importNationalizationStatus: "fully_nationalized",
      costTargetPurchaseId: "405cb58f-aea1-496f-bcef-904b7b7e4f63",
      customsDispatchNumber: "<value>",
      supplierInvoiceNumber: "<value>",
      invoiceDate: "<value>",
      accountDate: "<value>",
      dueDate: "<value>",
      paymentTermDays: 248808,
      vatPerceptionAmount: null,
      nationalTaxAmount: 790250,
      incomeTaxPerceptionAmount: 627395,
      grossIncomeTaxAmount: 610428,
      grossIncomeTaxBreakdown: [],
      municipalTaxAmount: 548528,
      internalTaxAmount: 211058,
      otherTaxAmount: 344011,
      subtotal: 652851,
      taxAmount: 857422,
      exemptAmount: 859503,
      total: null,
      balance: 149368,
      discount: null,
      vatBreakdown: [],
      notes: null,
      vatCategory: "fixed_assets",
      locationId: "f48bba46-ec85-46c3-b2d7-bd1637ffd411",
      currency: "Seychelles Rupee",
      exchangeRate: "<value>",
      pdfPath: "<value>",
      document: {
        status: "ready",
        url: "https://outlying-lady.info",
      },
      createdAt: new Date("2025-06-02T01:14:24.678Z"),
      supplier: {
        id: "0aa04cfa-f19d-4969-b36a-381b104c188d",
        name: "<value>",
        email: "Roberta.Thiel40@gmail.com",
        phone: "742.999.1195 x81295",
        taxId: "<id>",
        taxIdType: "<value>",
        taxCategory: "<value>",
        address: "452 Walnut Close",
        city: "Newport News",
        provinceId: "<id>",
        postalCode: "15596",
        paymentTermDays: 370922,
      },
      warehouse: {
        id: "5a5a230f-54b7-4c50-a54e-0c81569cfd6d",
        name: "<value>",
      },
      productsReceived: false,
      productsReturned: false,
      inventoryEffect: "receive",
      items: [],
    },
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `headers`                                                                        | Record<string, *string*[]>                                                       | :heavy_check_mark:                                                               | N/A                                                                              |
| `result`                                                                         | [models.ApiPurchaseDetailResponse](../../models/api-purchase-detail-response.md) | :heavy_check_mark:                                                               | N/A                                                                              |