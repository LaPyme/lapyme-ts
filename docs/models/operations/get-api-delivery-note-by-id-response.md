# GetApiDeliveryNoteByIdResponse

## Example Usage

```typescript
import { GetApiDeliveryNoteByIdResponse } from "lapyme/models/operations";

let value: GetApiDeliveryNoteByIdResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
    "key1": [],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      numberingMode: "managed",
      revision: 396475,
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
      id: "4d595840-7626-4d7f-a94b-27fc10221f23",
      number: "<value>",
      date: new Date("2025-08-29"),
      customer: {
        id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
        name: null,
      },
      customerLocationId: "fb61fb91-2127-44e9-88ee-75ad6fbe437e",
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      origin: {
        type: "sale",
        saleId: "a6e0dd29-180f-4c23-8c52-5926cccef009",
      },
      createdAt: new Date("2025-12-01T02:02:09.630Z"),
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
      deliveryNoteNumber: 487125,
      pointOfSale: {
        id: "9db51488-94ca-4b41-8f46-87ccc24bf34d",
        number: 623185,
        name: "<value>",
      },
      carrier: "<value>",
      deliveryAddress: "<value>",
      scheduledDate: new Date("2025-05-15"),
      deliveredAt: new Date("2024-07-28T00:16:04.481Z"),
      recipientName: "<value>",
      recipientDocument: "<value>",
      driverId: "789832b5-5e08-4633-8141-2f7414df3221",
      notes: "<value>",
      items: [
        {
          id: "1844d1d6-5c2b-4f08-ba32-c780a799ef63",
          saleItemId: "2173fd81-aaaf-49b1-94a7-90118e09a189",
          quantity: 1651.53,
          name: null,
          isCustom: true,
          warehouseId: "ad4af163-9c62-45a6-87ca-d81d334065ed",
          product: {
            id: "52ba8129-61a0-43f5-aabf-7a86dbbeb032",
            sku: "<value>",
            name: "<value>",
            optionNames: null,
            variantOptions: {},
            productType: "combo",
            kitUnits: 3323.24,
          },
        },
      ],
      updatedAt: new Date("2026-08-07T01:42:10.402Z"),
    },
  },
};
```

## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `headers`                                                                                 | Record<string, *string*[]>                                                                | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `result`                                                                                  | [models.ApiDeliveryNoteDetailResponse](../../models/api-delivery-note-detail-response.md) | :heavy_check_mark:                                                                        | N/A                                                                                       |