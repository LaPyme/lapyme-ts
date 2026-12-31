# ListApiDiscountsResponseBody

Discount, or the first answer for a repeated Idempotency-Key

## Example Usage

```typescript
import { ListApiDiscountsResponseBody } from "lapyme/models/operations";

let value: ListApiDiscountsResponseBody = {
  requestId: "<id>",
  data: [
    {
      object: "discount",
      id: "eba5be7b-3766-45d0-8b20-38bf14c6ad50",
      name: "<value>",
      status: "scheduled",
      kind: "product",
      valueType: "percentage",
      minimumType: "amount",
      quantityScope: "combined",
      currency: "ARS",
      bundle: {
        buyQuantity: 587954,
        discountedQuantity: 710790,
        percentage: 7892.42,
        target: "other",
      },
      appliesToAllProducts: true,
      appliesToAllCustomers: true,
      combinesWithProductDiscounts: false,
      startsOn: new Date("2024-09-23"),
      endsOn: new Date("2024-10-19"),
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
      customers: [
        {
          customerId: "7375ef4b-0e9d-4316-a2e1-3799a838d581",
          tagId: "044cc3b1-4ec1-4fa8-9cd9-6370f1a550c4",
          name: "<value>",
        },
      ],
      createdAt: new Date("2025-04-01T21:27:13.061Z"),
      updatedAt: new Date("2024-11-25T04:20:40.214Z"),
    },
  ],
  object: "list",
  url: "https://hopeful-captain.biz/",
  hasMore: true,
  nextCursor: "<value>",
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `requestId`                                                                       | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `data`                                                                            | [models.ApiSharedObject3587494f5e](../../models/api-shared-object3587494f5e.md)[] | :heavy_check_mark:                                                                | N/A                                                                               |
| `object`                                                                          | *"list"*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `url`                                                                             | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `hasMore`                                                                         | *boolean*                                                                         | :heavy_check_mark:                                                                | N/A                                                                               |
| `nextCursor`                                                                      | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |