# GetApiProductByIdResponse

## Example Usage

```typescript
import { GetApiProductByIdResponse } from "lapyme/models/operations";

let value: GetApiProductByIdResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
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
      tags: [],
      variantOptions: {
        "key": "<value>",
        "key1": "<value>",
      },
      isExempt: false,
      minimumStock: 5951.35,
      excludeFromReplenishment: false,
      metafields: [],
      variantMetafields: [
        {
          key: "<key>",
          value: false,
        },
      ],
      stockSummary: {
        totalQuantity: 373.8,
        warehouseCount: 247497,
        byWarehouse: [
          {
            warehouseId: "6b35a8ca-8353-4449-8182-ecbb3b4ebac9",
            warehouseName: "<value>",
            quantity: 1759.28,
            onHand: 8812.1,
            reservedQuantity: 1546.39,
            incomingQuantity: 4499.87,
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