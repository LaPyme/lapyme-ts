# ApiPurchaseOrderReceiptResponse

## Example Usage

```typescript
import { ApiPurchaseOrderReceiptResponse } from "lapyme/models";

let value: ApiPurchaseOrderReceiptResponse = {
  requestId: "<id>",
  data: {
    receipt: {
      object: "receipt",
      id: "<id>",
      items: [],
      purchaseOrderWarehouseId: "22d4c969-5447-4260-a1ab-187df703276a",
      affectedProducts: [
        {
          sku: "<value>",
          warehouseId: "<id>",
        },
      ],
    },
    purchaseOrder: {
      object: "purchase_order",
      id: "41d9088a-bdee-4956-87bb-8233fcf15924",
      orderNumber: 901721,
      formattedOrderNumber: "<value>",
      status: "draft",
      orderDate: new Date("2025-06-20"),
      expectedDate: new Date("2025-06-12"),
      currency: "Kyat",
      locationId: "a45a7fd5-160a-41a7-baa2-5367b011b0b2",
      supplier: {
        id: "e2951002-ed78-4cdc-b6db-24bd753fe994",
        name: "<value>",
        description: "duh even woot furiously injunction whenever why boohoo",
        email: "Hassie_Heaney@gmail.com",
        phone: "1-752-890-8078",
        taxIdType: "<value>",
        taxId: "<id>",
        taxCategory: "<value>",
        paymentTermDays: 968466,
        address: "850 Jaskolski Neck",
        apartment: "<value>",
        city: "Yasminestead",
        province: "<value>",
        postalCode: "67918",
      },
      warehouse: null,
      createdAt: new Date("2024-08-08T03:58:01.199Z"),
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
      warehouseId: "deb4c168-14e2-4a0e-a9dc-52f10a367aa6",
      notes: "<value>",
      items: [
        {
          id: "4c8af6c2-da59-40f0-959c-84fb366f7818",
          orderedQuantity: 1087.12,
          receivedQuantity: 7342.63,
          expectedUnitCost: 64228,
          product: {
            id: "44a55b6a-2fe8-41b8-ac36-bd90a3a4f4c6",
            name: "<value>",
            sku: "<value>",
            supplierSku: "<value>",
            productType: "combo",
            variantOptions: {
              "key": "<value>",
            },
            optionNames: [
              "<value 1>",
              "<value 2>",
              "<value 3>",
            ],
          },
        },
      ],
    },
    idempotentReplay: false,
  },
  warnings: [
    "<value 1>",
    "<value 2>",
  ],
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `requestId`                                                                                         | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `data`                                                                                              | [models.ApiPurchaseOrderReceiptResponseData](../models/api-purchase-order-receipt-response-data.md) | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `warnings`                                                                                          | *any*[]                                                                                             | :heavy_check_mark:                                                                                  | N/A                                                                                                 |