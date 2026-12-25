# ApiFundsTransferListResponseData

## Example Usage

```typescript
import { ApiFundsTransferListResponseData } from "lapyme/models";

let value: ApiFundsTransferListResponseData = {
  object: "funds_transfer",
  id: "eca5ae25-5ad4-422b-800b-c8a04dbc2b67",
  source: {
    balanceType: "safe",
    balanceId: "6ec03c4a-bc45-4405-96a4-1335131e6f59",
  },
  destination: {
    balanceType: "register",
    balanceId: "f145f08d-88a1-4eb8-81ec-b1e0ad375774",
  },
  amount: 693055,
  grossAmount: 300192,
  currency: "ARS",
  deductions: [
    {
      deductionType: "commission",
      taxKind: "suss",
      jurisdiction: "<value>",
      description:
        "bench deer curry um barracks finally twist times aside upbeat",
      amount: 854426,
    },
  ],
  occurredOn: new Date("2026-08-30"),
  reference: "<value>",
  description:
    "questionable for bandwidth openly however noisily minor yet fondly regarding",
  createdAt: new Date("2026-11-02T20:32:13.548Z"),
  updatedAt: new Date("2024-05-18T18:02:18.466Z"),
  voidedAt: new Date("2026-06-23T21:49:02.115Z"),
};
```

## Fields

| Field                                                                                                                              | Type                                                                                                                               | Required                                                                                                                           | Description                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `object`                                                                                                                           | *"funds_transfer"*                                                                                                                 | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `id`                                                                                                                               | *string*                                                                                                                           | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `source`                                                                                                                           | [models.ApiSharedObject16a22cc706](../models/api-shared-object16a22cc706.md)                                                       | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `destination`                                                                                                                      | [models.ApiSharedObject16a22cc706](../models/api-shared-object16a22cc706.md)                                                       | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `amount`                                                                                                                           | *number*                                                                                                                           | :heavy_check_mark:                                                                                                                 | What reached the destination. The source also lost the deductions.                                                                 |
| `grossAmount`                                                                                                                      | *number*                                                                                                                           | :heavy_check_mark:                                                                                                                 | What left the source: amount plus the deductions.                                                                                  |
| `currency`                                                                                                                         | *"ARS"*                                                                                                                            | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `deductions`                                                                                                                       | [models.ApiSharedObject75b5b30788](../models/api-shared-object75b5b30788.md)[]                                                     | :heavy_check_mark:                                                                                                                 | What a card processor kept before it deposited the rest. Empty for a transfer without discounts.                                   |
| `occurredOn`                                                                                                                       | [Date](../types/rfcdate.md)                                                                                                        | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `reference`                                                                                                                        | *string*                                                                                                                           | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `description`                                                                                                                      | *string*                                                                                                                           | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `createdAt`                                                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                      | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `updatedAt`                                                                                                                        | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                      | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |
| `voidedAt`                                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                      | :heavy_check_mark:                                                                                                                 | Set only when a repeated create request returns a transfer that was voided after it was created. Reads leave out voided transfers. |