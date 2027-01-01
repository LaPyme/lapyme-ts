# ApiCustomerLocationResponse

## Example Usage

```typescript
import { ApiCustomerLocationResponse } from "lapyme/models";

let value: ApiCustomerLocationResponse = {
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
    createdAt: new Date("2027-05-30T14:18:00.128Z"),
    updatedAt: new Date("2025-06-21T13:02:52.454Z"),
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `requestId`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `data`                                                                       | [models.ApiSharedObjecte6345f89bc](../models/api-shared-objecte6345f89bc.md) | :heavy_check_mark:                                                           | N/A                                                                          |