# ListApiOrdersResponse

## Example Usage

```typescript
import { ListApiOrdersResponse } from "lapyme/models/operations";

let value: ListApiOrdersResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
    "key2": [
      "<value 1>",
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
        orderDate: new Date("2024-12-10T22:21:49.351Z"),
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
        discountAmount: 968025,
        discountPercentage: 5774.34,
        subtotal: 761480,
        taxAmount: 887560,
        total: 866305,
        currency: "USD",
        orderStatus: "cancelled",
        preparationStatus: "fulfilled",
        invoicingStatus: "pending",
        notes: "<value>",
        createdAt: new Date("2025-10-11T11:49:38.258Z"),
        updatedAt: new Date("2024-12-05T04:06:37.660Z"),
        createdByName: "<value>",
        salespersonId: "802df7b1-96e9-4867-8c82-41e2468c6192",
        salespersonName: "<value>",
      },
    ],
    hasMore: true,
    nextCursor: "<value>",
    object: "list",
    url: "https://palatable-mobility.name/",
  },
};
```

## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `headers`                                                              | Record<string, *string*[]>                                             | :heavy_check_mark:                                                     | N/A                                                                    |
| `result`                                                               | [models.ApiOrderListResponse](../../models/api-order-list-response.md) | :heavy_check_mark:                                                     | N/A                                                                    |