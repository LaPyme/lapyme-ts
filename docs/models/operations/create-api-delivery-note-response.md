# CreateApiDeliveryNoteResponse

## Example Usage

```typescript
import { CreateApiDeliveryNoteResponse } from "lapyme/models/operations";

let value: CreateApiDeliveryNoteResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      numberingMode: "legacy",
      revision: 727755,
      legalIssuance: {
        id: "e483a906-fff4-4c6d-984c-49bf72fdd6bc",
        talonarioId: "19e08252-4cae-48ce-af51-86ddbd090f69",
        authorizationId: "cb717042-48a8-4d25-b2ad-42f22efd79af",
        number: 949000,
        formattedNumber: "<value>",
        emissionPoint: 208489,
        cai: "<value>",
        expiresOn: new Date("2026-09-28"),
        issuedOn: new Date("2024-08-29"),
        createdAt: new Date("2025-03-27T19:43:20.861Z"),
        createdBy: "0bdfea5f-cffe-481b-8520-0d8e46fd6f93",
        deliveryRevision: 224952,
        voidedAt: new Date("2025-01-30T21:25:14.238Z"),
        voidedBy: "7071c9ba-2a3f-4b89-a5cc-52dcdc803de4",
        voidReason: "<value>",
      },
      object: "delivery_note",
      id: "2ddca205-ff6a-4102-9f71-a68823c0c700",
      number: "<value>",
      date: new Date("2024-05-31"),
      customer: {
        id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
        name: null,
      },
      customerLocationId: null,
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      origin: {
        type: "custom",
      },
      createdAt: new Date("2026-08-14T01:44:14.253Z"),
      contentHash: "<value>",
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
      eligibleTalonarios: [
        {
          id: "8a66b1d4-cf79-47f5-9a29-d0f7b668e960",
          name: "<value>",
          emissionPoint: 920988,
          nextNumber: 658838,
          layoutRevisionId: "30817058-d450-4426-a258-273f75e66de4",
          cai: "<value>",
          expiresOn: new Date("2026-02-12"),
        },
      ],
      deliveryNoteNumber: 499195,
      pointOfSale: null,
      carrier: "<value>",
      deliveryAddress: "<value>",
      scheduledDate: new Date("2026-08-27"),
      deliveredAt: new Date("2026-08-01T07:30:43.798Z"),
      recipientName: "<value>",
      recipientDocument: "<value>",
      driverId: "7d2dee74-1653-4dcb-a7e9-8aa29745f83a",
      notes: "<value>",
      items: [],
      updatedAt: new Date("2026-06-22T01:59:39.866Z"),
      idempotentReplay: false,
    },
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `headers`                                                                               | Record<string, *string*[]>                                                              | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `result`                                                                                | [models.ApiDeliveryNoteWriteResponse](../../models/api-delivery-note-write-response.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |