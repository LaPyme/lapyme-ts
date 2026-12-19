# ListApiProductsResponse

## Example Usage

```typescript
import { ListApiProductsResponse } from "lapyme/models/operations";

let value: ListApiProductsResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [],
    "key2": [],
  },
  result: {
    requestId: "<id>",
    data: [
      {
        id: "64927157-5c43-4c4f-994a-ca205b8e6354",
        name: "<value>",
        description: null,
        category: {
          id: "266530ce-75cf-40a4-81e8-226c43eeb6d9",
          name: "<value>",
          parent: {
            id: "060fdce2-939b-4226-9734-18f02e69ca6e",
            name: "<value>",
          },
        },
        sku: "<value>",
        supplierSku: "<value>",
        barcode: "<value>",
        imageUrl: "https://negligible-design.org",
        currency: "Pound Sterling",
        cost: 3753.56,
        price: 0.25,
        markupPercentage: 8048.83,
        taxRate: {
          id: 5953.74,
          value: 2985.8,
        },
        defaultSupplier: {
          id: "1a0859f3-d6fb-4826-b911-99d39354733b",
          name: "<value>",
        },
        productType: "product",
        visibility: "both",
        availableInPos: true,
        isActive: true,
        organizationSlug: "<value>",
        createdAt: new Date("2024-03-01T14:44:11.805Z"),
        updatedAt: new Date("2024-03-01T07:53:43.841Z"),
        tracking: "serial",
        object: "product",
        variantGroupId: "5f10df9c-248b-47d8-beb6-77f9a3d2c8e1",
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
        variantOptions: {
          "key": "<value>",
        },
        optionNames: [
          "<value 1>",
        ],
      },
    ],
    hasMore: true,
    nextCursor: "<value>",
    object: "list",
    url: "https://specific-confusion.info/",
  },
};
```

## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `headers`                                                                  | Record<string, *string*[]>                                                 | :heavy_check_mark:                                                         | N/A                                                                        |
| `result`                                                                   | [models.ApiProductListResponse](../../models/api-product-list-response.md) | :heavy_check_mark:                                                         | N/A                                                                        |