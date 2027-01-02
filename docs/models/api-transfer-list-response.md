# ApiTransferListResponse

## Example Usage

```typescript
import { ApiTransferListResponse } from "lapyme/models";

let value: ApiTransferListResponse = {
  requestId: "<id>",
  data: [
    {
      object: "stock_transfer",
      id: "ea642590-5c70-425e-9b88-1c38484d8f8c",
      organizationId: "a1b68e25-9e92-4fa4-bf1d-3261b2d04c41",
      sourceWarehouseId: "f37ebba9-fb5c-4483-ab47-bd906733ede0",
      targetWarehouseId: "4c914a82-130d-4498-8d27-807bcf317991",
      transferDate: new Date("2026-08-04T09:08:14.939Z"),
      notes: "<value>",
      status: "closed_with_difference",
      createdAt: new Date("2026-01-16T04:57:38.066Z"),
      updatedAt: new Date("2026-06-26T04:45:58.769Z"),
      createdBy: "7601cd56-ba46-49fb-92a8-5de7f983d252",
      updatedBy: "25709a4f-ace4-4291-958d-05c67aad8dbb",
      sourceWarehouse: {
        id: "7aa94cab-290a-4268-8749-e7435e10838d",
        name: "<value>",
      },
      targetWarehouse: {
        id: "e33fb221-93a9-4b25-83b1-4e9cce912575",
        name: "<value>",
      },
      items: [
        {
          id: "bc6c0f00-5d57-4482-a2b5-ef8c76fc95d0",
          productId: "71d87c70-d6e4-4d8d-bd30-8229d33c08a6",
          quantity: 658.07,
          receivedQuantity: 3113.64,
          rejectedQuantity: 6187.91,
          product: {
            id: "51a1e5d3-1df8-44a5-bb8d-026b7a1fe6ca",
            name: "<value>",
            sku: "<value>",
            productType: "product",
            variantOptions: {},
            optionNames: null,
          },
        },
      ],
      tags: [
        {
          object: "tag",
          id: "b6e29039-6b35-4a8c-8a83-53449182ecbb",
          scope: "purchase",
          name: "<value>",
          slug: "<value>",
          color: "violet",
          description: "loftily lest design yuck darn into annex righteously",
          archivedAt: new Date("2026-04-28T10:10:03.145Z"),
          createdAt: new Date("2025-09-20T01:52:33.648Z"),
          updatedAt: new Date("2027-12-13T22:51:41.064Z"),
        },
      ],
    },
  ],
  hasMore: false,
  nextCursor: null,
  object: "list",
  url: "https://nervous-wedding.net",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `requestId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `data`                                                                         | [models.ApiSharedObject29aea9dac9](../models/api-shared-object29aea9dac9.md)[] | :heavy_check_mark:                                                             | N/A                                                                            |
| `hasMore`                                                                      | *boolean*                                                                      | :heavy_check_mark:                                                             | N/A                                                                            |
| `nextCursor`                                                                   | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `object`                                                                       | [models.ApiSharedEnum8d46e1ec20](../models/api-shared-enum8d46e1ec20.md)       | :heavy_check_mark:                                                             | List-envelope discriminator.                                                   |
| `url`                                                                          | *string*                                                                       | :heavy_check_mark:                                                             | Requested list path.                                                           |