# ApiBankAccountDetailResponse

## Example Usage

```typescript
import { ApiBankAccountDetailResponse } from "lapyme/models";

let value: ApiBankAccountDetailResponse = {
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
    openingBalanceDate: new Date("2026-02-14"),
    usesCheckbook: true,
    status: "inactive",
    createdAt: new Date("2025-07-28T08:33:14.859Z"),
    updatedAt: new Date("2024-12-03T20:25:51.113Z"),
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `requestId`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `data`                                                                       | [models.ApiSharedObjectd862a95f13](../models/api-shared-objectd862a95f13.md) | :heavy_check_mark:                                                           | N/A                                                                          |