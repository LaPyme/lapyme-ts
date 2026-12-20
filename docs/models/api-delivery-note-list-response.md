# ApiDeliveryNoteListResponse

## Example Usage

```typescript
import { ApiDeliveryNoteListResponse } from "lapyme/models";

let value: ApiDeliveryNoteListResponse = {
  requestId: "<id>",
  object: "list",
  url: "https://golden-whack.biz/",
  data: [
    {
      numberingMode: "managed",
      revision: 92681,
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
      id: "e330fb1c-d922-4ec8-9309-916e8bc55685",
      number: "<value>",
      date: new Date("2026-05-27"),
      customer: {
        id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
        name: null,
      },
      customerLocationId: "731671e1-7f04-496c-b60a-24f577928a1e",
      customerLocation: {
        id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
        name: "<value>",
      },
      origin: {
        type: "sale",
        saleId: "9c5c8bbd-eecb-445a-a3e9-3f9cc0604397",
      },
      createdAt: new Date("2026-09-27T04:33:29.425Z"),
    },
  ],
  hasMore: true,
  nextCursor: null,
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `requestId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `object`                                                                                      | *"list"*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `url`                                                                                         | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `data`                                                                                        | [models.ApiDeliveryNoteListResponseData](../models/api-delivery-note-list-response-data.md)[] | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `hasMore`                                                                                     | *boolean*                                                                                     | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `nextCursor`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |