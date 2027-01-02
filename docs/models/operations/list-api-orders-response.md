# ListApiOrdersResponse

## Example Usage

```typescript
import { ListApiOrdersResponse } from "lapyme/models/operations";

let value: ListApiOrdersResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: [
      {
        object: "order",
        id: "837ab5bc-b4da-4812-8bca-0f1166fc1aad",
        orderNumber: "<value>",
        rawOrderNumber: 973125,
        externalOrderReference: "<value>",
        orderDate: new Date("2025-12-11T14:48:37.645Z"),
        customerId: "f20d4e9c-4db8-4fba-b236-5f1c8021df91",
        customerName: "<value>",
        customerTaxId: "<id>",
        customerLocationId: "da2a3268-9545-4968-9be3-ebfccbab3f76",
        customerLocation: {
          id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
          name: "<value>",
        },
        itemsCount: 89780,
        totalUnits: 2570.92,
        discountSource: "automatic",
        discountId: "cedbfa26-9480-42df-b7b1-96e9867c8241",
        discountName: "<value>",
        discountAmount: 285113,
        discountPercentage: 5558.36,
        subtotal: 765376,
        taxAmount: 398543,
        total: 122573,
        currency: "USD",
        orderStatus: "open",
        preparationStatus: "unfulfilled",
        invoicingStatus: "pending",
        notes: "<value>",
        createdAt: new Date("2025-10-16T21:49:17.725Z"),
        updatedAt: new Date("2026-10-11T00:18:25.833Z"),
        createdByName: "<value>",
        salespersonId: "98e6b449-3ffb-4d91-b8bf-38298c2e4dbb",
        salespersonName: "<value>",
      },
    ],
    hasMore: false,
    nextCursor: "<value>",
    object: "list",
    url: "https://fatherly-bathhouse.biz/",
  },
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `headers`                                                              | Record<string, *string*[]>                                             | :heavy_check_mark:                                                     | N/A                                                                    |
| `result`                                                               | [models.ApiOrderListResponse](../../models/api-order-list-response.md) | :heavy_check_mark:                                                     | N/A                                                                    |