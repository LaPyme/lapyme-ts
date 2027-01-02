# UpdateApiBankAccountResponse

## Example Usage

```typescript
import { UpdateApiBankAccountResponse } from "lapyme/models/operations";

let value: UpdateApiBankAccountResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key2": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "bank_account",
      id: "b5546bbe-bf3f-41ad-8cc9-5c096fbba847",
      kind: "credit_card",
      bankName: "<value>",
      accountName: "<value>",
      cbu: "<value>",
      alias: "<value>",
      currency: "ARS",
      openingBalance: 381690,
      openingBalanceDate: new Date("2027-02-14"),
      usesCheckbook: true,
      status: "inactive",
      createdAt: new Date("2026-07-28T19:58:37.127Z"),
      updatedAt: new Date("2025-12-04T13:01:57.581Z"),
    },
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `headers`                                                                               | Record<string, *string*[]>                                                              | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `result`                                                                                | [models.ApiBankAccountDetailResponse](../../models/api-bank-account-detail-response.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |