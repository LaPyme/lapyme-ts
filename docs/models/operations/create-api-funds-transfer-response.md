# CreateApiFundsTransferResponse

## Example Usage

```typescript
import { CreateApiFundsTransferResponse } from "lapyme/models/operations";

let value: CreateApiFundsTransferResponse = {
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
    "key2": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "funds_transfer",
      id: "78532e58-7c7a-4aea-a840-fab0cc205fa7",
      source: {
        balanceType: "safe",
        balanceId: "6ec03c4a-bc45-4405-96a4-1335131e6f59",
      },
      destination: {
        balanceType: "register",
        balanceId: "f145f08d-88a1-4eb8-81ec-b1e0ad375774",
      },
      amount: 387135,
      grossAmount: 932292,
      currency: "ARS",
      deductions: [],
      occurredOn: new Date("2025-07-21"),
      reference: "<value>",
      description: "deceivingly anticodon partially though whoever far",
      createdAt: new Date("2026-05-01T19:30:50.133Z"),
      updatedAt: new Date("2025-05-19T06:22:17.408Z"),
      voidedAt: null,
      accountingEffects: [],
    },
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `headers`                                                                                   | Record<string, *string*[]>                                                                  | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `result`                                                                                    | [models.ApiFundsTransferDetailResponse](../../models/api-funds-transfer-detail-response.md) | :heavy_check_mark:                                                                          | N/A                                                                                         |