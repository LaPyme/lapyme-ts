# ListApiCustomerLocationsResponse

## Example Usage

```typescript
import { ListApiCustomerLocationsResponse } from "lapyme/models/operations";

let value: ListApiCustomerLocationsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
    ],
    "key2": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    object: "list",
    url: "https://reflecting-language.net/",
    data: [
      {
        object: "customer_location",
        id: "60a902ce-9418-4b30-bc9b-86202e73ccdf",
        customerId: "3b4dbb1a-5be4-44d0-9831-4c542a9f5fd1",
        name: "<value>",
        country: "Iceland",
        province: "<value>",
        city: "North Edwardostad",
        address: "93049 Corwin Neck",
        apartment: null,
        postalCode: "27302",
        deliveryAddress: "<value>",
        deliveryCarrier: "<value>",
        email: null,
        phone: "(937) 281-1992 x16726",
        isActive: true,
        createdAt: new Date("2026-10-07T13:22:20.243Z"),
        updatedAt: new Date("2026-05-17T13:32:36.300Z"),
      },
    ],
    hasMore: true,
    nextCursor: "<value>",
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `headers`                                                                                     | Record<string, *string*[]>                                                                    | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `result`                                                                                      | [models.ApiCustomerLocationListResponse](../../models/api-customer-location-list-response.md) | :heavy_check_mark:                                                                            | N/A                                                                                           |