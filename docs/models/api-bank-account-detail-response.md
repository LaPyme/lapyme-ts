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
    openingBalanceDate: new Date("2027-02-14"),
    usesCheckbook: true,
    status: "inactive",
    createdAt: new Date("2026-07-28T19:58:37.127Z"),
    updatedAt: new Date("2025-12-04T13:01:57.581Z"),
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `requestId`                                                                  | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `data`                                                                       | [models.ApiSharedObject6bf5092465](../models/api-shared-object6bf5092465.md) | :heavy_check_mark:                                                           | N/A                                                                          |