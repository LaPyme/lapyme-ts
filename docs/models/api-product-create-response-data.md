# ApiProductCreateResponseData

## Example Usage

```typescript
import { ApiProductCreateResponseData } from "lapyme/models";

let value: ApiProductCreateResponseData = {
  product: {
    id: "4be7e44d-e025-41cb-a98f-12d48698b5e5",
    name: "<value>",
    description: "vice junior scoff zowie scoff powerfully psst",
    category: null,
    sku: "<value>",
    supplierSku: "<value>",
    barcode: "<value>",
    imageUrl: "https://pessimistic-tabletop.name",
    currency: "Cape Verde Escudo",
    cost: 7340.09,
    price: 6496.5,
    markupPercentage: 5859.18,
    taxRate: {
      id: 5953.74,
      value: 2985.8,
    },
    defaultSupplier: {
      id: "1a0859f3-d6fb-4826-b911-99d39354733b",
      name: "<value>",
    },
    productType: "product",
    visibility: "system",
    availableInPos: false,
    isActive: true,
    organizationSlug: "<value>",
    createdAt: new Date("2025-11-25T01:49:48.226Z"),
    updatedAt: new Date("2024-01-26T22:08:44.823Z"),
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
    variantGroupId: "439384ca-58cf-43b3-b971-8b0704841ecf",
    tags: [],
    variantOptions: {
      "key": "<value>",
    },
    isExempt: false,
    minimumStock: 3809.89,
    excludeFromReplenishment: false,
    metafields: [],
    variantMetafields: [
      {
        key: "<key>",
        value: "<value>",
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
  variants: [
    {
      id: "ebab572c-9cb6-43b0-b90b-7966528f6c7e",
      sku: "<value>",
      variantOptions: {
        "key": "<value>",
        "key1": "<value>",
      },
    },
  ],
  idempotentReplay: false,
  costConversions: [],
};
```

## Fields

| Field                                                                                                                                      | Type                                                                                                                                       | Required                                                                                                                                   | Description                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `product`                                                                                                                                  | [models.ApiSharedObjectefc7280bed](../models/api-shared-objectefc7280bed.md)                                                               | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |
| `variants`                                                                                                                                 | [models.ApiProductCreateResponseVariant](../models/api-product-create-response-variant.md)[]                                               | :heavy_check_mark:                                                                                                                         | Every variant of the created product, including the one in product. One entry for a product without variants.                              |
| `idempotentReplay`                                                                                                                         | *boolean*                                                                                                                                  | :heavy_check_mark:                                                                                                                         | N/A                                                                                                                                        |
| `costConversions`                                                                                                                          | [models.ApiSharedObjectcbcdbf3dfa](../models/api-shared-objectcbcdbf3dfa.md)[]                                                             | :heavy_check_mark:                                                                                                                         | USD conversions used by this save. Empty when no conversion was resolved or costs are hidden. Create replay returns the original evidence. |