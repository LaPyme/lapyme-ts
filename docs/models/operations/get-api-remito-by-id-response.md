# GetApiRemitoByIdResponse

## Example Usage

```typescript
import { GetApiRemitoByIdResponse } from "lapyme/models/operations";

let value: GetApiRemitoByIdResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      id: "b74fac62-3b20-4e04-8a73-0afc87ac148d",
      number: "<value>",
      date: new Date("2026-10-27"),
      customer: {
        id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
        name: null,
      },
      customerLocationId: "216e1b4c-2317-4ac1-80c8-3c1d10a2c0d1",
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      origin: {
        type: "custom",
      },
      created: new Date("2025-08-31T04:19:26.404Z"),
      issuer: {
        legalName: "<value>",
        taxId: "<id>",
        taxIdType: "<value>",
        taxCategory: "<value>",
        address: "63932 Emile Branch",
        apartment: "<value>",
        city: "New Kale",
        province: "<value>",
        postalCode: "55214-3670",
        phone: "(742) 340-9188 x225",
        grossIncomeTaxAmount: "<value>",
        activitiesStartedAt: "<value>",
      },
      remitoNumber: 815510,
      pointOfSale: {
        id: "9db51488-94ca-4b41-8f46-87ccc24bf34d",
        number: 623185,
        name: "<value>",
      },
      carrier: "<value>",
      deliveryAddress: "<value>",
      scheduledDate: new Date("2026-01-14"),
      deliveredAt: new Date("2024-03-30T08:27:28.863Z"),
      recipientName: "<value>",
      recipientDni: "<value>",
      driverId: "bd54623e-bede-46f3-bcce-9e4c369eebc6",
      notes: null,
      items: [],
      updated: new Date("2024-03-22T22:20:30.109Z"),
    },
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `headers`                                                                    | Record<string, *string*[]>                                                   | :heavy_check_mark:                                                           | N/A                                                                          |
| `result`                                                                     | [models.ApiRemitoDetailResponse](../../models/api-remito-detail-response.md) | :heavy_check_mark:                                                           | N/A                                                                          |