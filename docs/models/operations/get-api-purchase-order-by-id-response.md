# GetApiPurchaseOrderByIdResponse

## Example Usage

```typescript
import { GetApiPurchaseOrderByIdResponse } from "lapyme/models/operations";

let value: GetApiPurchaseOrderByIdResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "purchase_order",
      id: "b211e0c9-f6c2-4f91-aca1-b72138c7b900",
      orderNumber: 169124,
      formattedOrderNumber: "<value>",
      status: "sent",
      orderDate: new Date("2025-01-23"),
      expectedDate: null,
      currency: "Pataca",
      locationId: "ebacdb2a-1c5e-4eee-a30f-5983b0f8c084",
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
      warehouse: {
        id: "5a5a230f-54b7-4c50-a54e-0c81569cfd6d",
        name: "<value>",
      },
      createdAt: new Date("2025-10-12T03:05:49.286Z"),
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
      warehouseId: "8043432f-71df-4a40-903b-0b2207e252c9",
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
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `headers`                                                                                   | Record<string, *string*[]>                                                                  | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `result`                                                                                    | [models.ApiPurchaseOrderDetailResponse](../../models/api-purchase-order-detail-response.md) | :heavy_check_mark:                                                                          | N/A                                                                                         |