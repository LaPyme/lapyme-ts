# GetApiProductByIdResponse

## Example Usage

```typescript
import { GetApiProductByIdResponse } from "lapyme/models/operations";

let value: GetApiProductByIdResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      id: "faccbb36-87b8-4e86-9767-38b5da1cacbd",
      name: "<value>",
      description: "fruitful fervently ramp meh",
      category: {
        id: "2d8f757f-880c-44ea-a2a2-181f028ad2c8",
        name: "<value>",
      },
      sku: "<value>",
      supplierSku: "<value>",
      barcode: "<value>",
      imageUrl: "https://unselfish-tuba.biz",
      currency: "CFA Franc BCEAO",
      cost: 9910.27,
      price: 8680.92,
      markupPercentage: 6879.17,
      taxRate: {
        id: 5953.74,
        value: 2985.8,
      },
      defaultSupplier: {
        id: "1a0859f3-d6fb-4826-b911-99d39354733b",
        name: "<value>",
      },
      productType: "combo",
      visibility: "sales",
      availableInPos: true,
      isActive: true,
      organizationSlug: "<value>",
      createdAt: new Date("2025-09-08T01:04:54.129Z"),
      updatedAt: new Date("2026-10-08T03:44:33.498Z"),
      components: [
        {
          productId: "478b0e90-aa06-4fbe-928f-0ddf5869999b",
          name: "<value>",
          sku: "<value>",
          quantity: 7539.54,
        },
      ],
      tracking: "lot",
      object: "product",
      variantGroupId: "f0534fde-5aab-42c7-8846-481a8278eead",
      salePrice: 416954,
      finalPrice: 648641,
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
      variantOptions: {
        "key": "<value>",
        "key1": "<value>",
      },
      isExempt: false,
      minimumStock: 5640.74,
      excludeFromReplenishment: false,
      metafields: [
        {
          key: "<key>",
          value: true,
        },
      ],
      variantMetafields: [
        {
          key: "<key>",
          value: true,
        },
      ],
      stockSummary: {
        totalQuantity: 1039.97,
        warehouseCount: 199204,
        byWarehouse: [
          {
            warehouseId: "b31e7a52-b0e8-4cdd-aa12-4dcd42695feb",
            warehouseName: "<value>",
            quantity: 7545.32,
            onHand: 7569.47,
            reservedQuantity: 9473.33,
            incomingQuantity: 4340.54,
          },
        ],
      },
    },
  },
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `headers`                                                                      | Record<string, *string*[]>                                                     | :heavy_check_mark:                                                             | N/A                                                                            |
| `result`                                                                       | [models.ApiProductDetailResponse](../../models/api-product-detail-response.md) | :heavy_check_mark:                                                             | N/A                                                                            |