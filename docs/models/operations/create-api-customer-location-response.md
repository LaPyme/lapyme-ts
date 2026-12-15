# CreateApiCustomerLocationResponse

## Example Usage

```typescript
import { CreateApiCustomerLocationResponse } from "lapyme/models/operations";

let value: CreateApiCustomerLocationResponse = {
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
    data: {
      object: "customer_location",
      id: "5b5ee46c-0b15-4623-9260-38bd881dd3cc",
      customerId: "6bb260fa-333a-4275-b215-6f38cc86af60",
      name: "<value>",
      country: "Virgin Islands, British",
      province: "<value>",
      city: "Jeremybury",
      address: "259 The Mount",
      apartment: "<value>",
      postalCode: "25136",
      deliveryAddress: "<value>",
      deliveryCarrier: "<value>",
      email: "Aubree75@hotmail.com",
      phone: "797-464-1230 x309",
      isActive: true,
      createdAt: new Date("2026-05-30T09:34:43.854Z"),
      updatedAt: new Date("2024-06-20T16:48:27.954Z"),
    },
  },
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `headers`                                                                            | Record<string, *string*[]>                                                           | :heavy_check_mark:                                                                   | N/A                                                                                  |
| `result`                                                                             | [models.ApiCustomerLocationResponse](../../models/api-customer-location-response.md) | :heavy_check_mark:                                                                   | N/A                                                                                  |