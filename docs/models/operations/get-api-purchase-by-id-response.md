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
          id: "b6e29039-6b35-4a8c-8a83-53449182ecbb",
          scope: "purchase",
          name: "<value>",
          slug: "<value>",
          color: "violet",
          description: "loftily lest design yuck darn into annex righteously",
          archivedAt: new Date("2025-04-27T20:44:28.354Z"),
          createdAt: new Date("2024-09-19T07:37:12.693Z"),
          updatedAt: new Date("2026-12-13T22:27:57.047Z"),
        },
      ],
      voucherType: "<value>",
      importDocumentRole: "commercial_invoice",
      importSourcePurchaseId: "399b6021-2a82-4b75-aca9-98fb65f136c5",
      importNationalizationStatus: "partially_nationalized",
      costTargetPurchaseId: "1c3ed2bf-97cc-4534-a08f-2eb6e1085861",
      customsDispatchNumber: "<value>",
      supplierInvoiceNumber: "<value>",
      invoiceDate: "<value>",
      accountDate: "<value>",
      dueDate: "<value>",
      paymentTermDays: null,
      vatPerceptionAmount: 21946,
      nationalTaxAmount: 227218,
      incomeTaxPerceptionAmount: 782937,
      grossIncomeTaxAmount: 796005,
      grossIncomeTaxBreakdown: [],
      municipalTaxAmount: 287276,
      internalTaxAmount: 976564,
      otherTaxAmount: 728860,
      subtotal: 170985,
      taxAmount: 998921,
      exemptAmount: 387896,
      total: 217982,
      balance: 879381,
      discount: 743008,
      vatBreakdown: [],
      notes: "<value>",
      vatCategory: null,
      locationId: "b4ff6962-e55f-4ee4-b424-fe5405cb58fa",
      currency: "Pakistan Rupee",
      exchangeRate: "<value>",
      pdfPath: "<value>",
      document: {
        status: "failed",
        url: "https://steep-transom.org",
      },
      createdAt: new Date("2025-09-25T05:54:39.755Z"),
      supplier: null,
      warehouse: {
        id: "b7b7e4f6-3e46-42ea-9330-6caae9348e3a",
        name: "<value>",
      },
      productsReceived: true,
      productsReturned: false,
      inventoryEffect: "receive",
      items: [
        {
          id: "ad082160-978f-448b-bba4-6ec856c32d7b",
          name: null,
          quantity: 3809.95,
          unitCost: 445735,
          subtotal: 947835,
          taxRateId: 260230,
          isExempt: null,
          isCustomsCharge: true,
          customsChargeInTaxableBase: false,
          total: 351440,
          discountPercentage: 4677.75,
          purchaseOrderItemId: "9857450a-a04c-4faf-919d-96936a381b10",
          vatCategory: "goods",
          product: {
            id: "8dceb2d9-e260-4cfa-b73e-ef22e9d14f84",
            sku: "<value>",
            supplierSku: "<value>",
            name: "<value>",
            productType: "combo",
          },
          purchaseOrder: {
            id: "cead94a7-198e-4ac5-845a-5a230f54b7c5",
            formattedOrderNumber: "<value>",
          },
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `headers`                                                                        | Record<string, *string*[]>                                                       | :heavy_check_mark:                                                               | N/A                                                                              |
| `result`                                                                         | [models.ApiPurchaseDetailResponse](../../models/api-purchase-detail-response.md) | :heavy_check_mark:                                                               | N/A                                                                              |