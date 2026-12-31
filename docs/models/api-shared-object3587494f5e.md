# ApiSharedObject3587494f5e

## Example Usage

```typescript
import { ApiSharedObject3587494f5e } from "lapyme/models";

let value: ApiSharedObject3587494f5e = {
  object: "discount",
  id: "68fac74c-346a-47fa-a63c-4a40c9dbdc42",
  name: "<value>",
  status: "scheduled",
  kind: "bundle",
  valueType: "amount",
  minimumType: "none",
  quantityScope: "per_product",
  currency: "ARS",
  bundle: {
    buyQuantity: 587954,
    discountedQuantity: 710790,
    percentage: 7892.42,
    target: "other",
  },
  appliesToAllProducts: true,
  appliesToAllCustomers: true,
  combinesWithProductDiscounts: true,
  startsOn: new Date("2025-12-23"),
  endsOn: new Date("2024-04-24"),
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
  excludedProducts: [
    {
      categoryId: "8d9c9ffa-4211-4333-805c-1046f64dabad",
      tagId: "bf4860a4-5cd0-4047-8cc2-b93c909cb2d7",
      variantGroupId: "51be5985-8de1-410a-976f-6c487973e185",
      productId: "c22e3926-cdd1-4cb7-9174-de185d9bf2b5",
      name: "<value>",
    },
  ],
  bundleProducts: [],
  customers: [],
  createdAt: new Date("2024-05-14T01:35:39.888Z"),
  updatedAt: new Date("2026-09-16T16:41:43.213Z"),
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `object`                                                                                            | *"discount"*                                                                                        | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `id`                                                                                                | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `name`                                                                                              | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `status`                                                                                            | [models.ApiSharedEnum59f5ff4a03](../models/api-shared-enum59f5ff4a03.md)                            | :heavy_check_mark:                                                                                  | Read only. It comes from the dates and from pause and resume: active, scheduled, expired or paused. |
| `kind`                                                                                              | [models.ApiSharedEnum5cba92470e](../models/api-shared-enum5cba92470e.md)                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `valueType`                                                                                         | [models.ApiSharedEnume63efeff45](../models/api-shared-enume63efeff45.md)                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `minimumType`                                                                                       | [models.ApiSharedEnum18aae94bf2](../models/api-shared-enum18aae94bf2.md)                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `quantityScope`                                                                                     | [models.ApiSharedEnumea9f2be14e](../models/api-shared-enumea9f2be14e.md)                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `currency`                                                                                          | *"ARS"*                                                                                             | :heavy_check_mark:                                                                                  | Every amount of a discount is in ARS cents, with IVA.                                               |
| `bundle`                                                                                            | [models.ApiSharedObjectd5b0377288](../models/api-shared-objectd5b0377288.md)                        | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `appliesToAllProducts`                                                                              | *boolean*                                                                                           | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `appliesToAllCustomers`                                                                             | *boolean*                                                                                           | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `combinesWithProductDiscounts`                                                                      | *boolean*                                                                                           | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `startsOn`                                                                                          | [Date](../types/rfcdate.md)                                                                         | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `endsOn`                                                                                            | [Date](../types/rfcdate.md)                                                                         | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `tiers`                                                                                             | [models.ApiSharedObjecte1b4c2fa00](../models/api-shared-objecte1b4c2fa00.md)[]                      | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `products`                                                                                          | [models.ApiSharedObject281f7efb86](../models/api-shared-object281f7efb86.md)[]                      | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `excludedProducts`                                                                                  | [models.ApiSharedObject281f7efb86](../models/api-shared-object281f7efb86.md)[]                      | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `bundleProducts`                                                                                    | [models.ApiSharedObject281f7efb86](../models/api-shared-object281f7efb86.md)[]                      | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `customers`                                                                                         | [models.ApiSharedObjectddde1491b1](../models/api-shared-objectddde1491b1.md)[]                      | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `createdAt`                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)       | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `updatedAt`                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)       | :heavy_check_mark:                                                                                  | N/A                                                                                                 |