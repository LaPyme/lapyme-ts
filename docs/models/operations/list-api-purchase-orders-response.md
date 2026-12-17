# ListApiPurchaseOrdersResponse

## Example Usage

```typescript
import { ListApiPurchaseOrdersResponse } from "lapyme/models/operations";

let value: ListApiPurchaseOrdersResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    data: [
      {
        object: "purchase_order",
        id: "9773fd12-0f31-4ef1-b61e-1b31c858888a",
        orderNumber: 583348,
        formattedOrderNumber: "<value>",
        status: "sent",
        orderDate: new Date("2024-07-01"),
        expectedDate: null,
        currency: "Trinidad and Tobago Dollar",
        locationId: "f4e712e3-5eee-48c0-94d7-da0d0822a24a",
        supplier: {
          id: "73701df9-cc25-4f39-89d3-0ecc1c8cf71d",
          name: "<value>",
        },
        warehouse: {
          id: "5a5a230f-54b7-4c50-a54e-0c81569cfd6d",
          name: "<value>",
        },
        createdAt: new Date("2025-08-30T18:46:30.151Z"),
        tags: [],
      },
    ],
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `headers`                                                                               | Record<string, *string*[]>                                                              | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `result`                                                                                | [models.ApiPurchaseOrderListResponse](../../models/api-purchase-order-list-response.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |