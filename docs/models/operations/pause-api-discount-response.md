# PauseApiDiscountResponse

## Example Usage

```typescript
import { PauseApiDiscountResponse } from "lapyme/models/operations";

let value: PauseApiDiscountResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "discount",
      id: "af0bdd6d-fe3b-4a8a-bc9d-1076832b2aab",
      name: "<value>",
      status: "active",
      kind: "product",
      valueType: "final_price",
      minimumType: "quantity",
      quantityScope: "combined",
      currency: "ARS",
      bundle: {
        buyQuantity: 587954,
        discountedQuantity: 710790,
        percentage: 7892.42,
        target: "other",
      },
      appliesToAllProducts: true,
      appliesToAllCustomers: false,
      combinesWithProductDiscounts: true,
      startsOn: new Date("2025-04-30"),
      endsOn: null,
      tiers: [],
      products: [
        {
          categoryId: "86624fd5-f9f5-49d1-9c8b-034bf5cd2d5b",
          tagId: "6771d61b-79bd-4d10-bf1c-698476552049",
          variantGroupId: "e760732f-e89d-4ab1-bbe8-4bba04cc1538",
          productId: "8676bd14-6e1a-4874-86b9-e4ce5394e57d",
          name: "<value>",
        },
      ],
      excludedProducts: [],
      bundleProducts: [],
      customers: [],
      createdAt: new Date("2024-08-12T13:24:39.924Z"),
      updatedAt: new Date("2025-04-07T01:18:02.234Z"),
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `headers`                                                                       | Record<string, *string*[]>                                                      | :heavy_check_mark:                                                              | N/A                                                                             |
| `result`                                                                        | [models.ApiSharedObjectb9119e8b8e](../../models/api-shared-objectb9119e8b8e.md) | :heavy_check_mark:                                                              | N/A                                                                             |