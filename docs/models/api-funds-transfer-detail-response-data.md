# ApiFundsTransferDetailResponseData

## Example Usage

```typescript
import { ApiFundsTransferDetailResponseData } from "lapyme/models";

let value: ApiFundsTransferDetailResponseData = {
  object: "funds_transfer",
  id: "8b0d0f38-da89-45c3-8e10-07a3392dd367",
  source: {
    balanceType: "safe",
    balanceId: "6ec03c4a-bc45-4405-96a4-1335131e6f59",
  },
  destination: {
    balanceType: "register",
    balanceId: "f145f08d-88a1-4eb8-81ec-b1e0ad375774",
  },
  amount: 178247,
  grossAmount: 174089,
  currency: "ARS",
  deductions: [],
  occurredOn: new Date("2026-03-25"),
  reference: "<value>",
  description:
    "pish about solace whispered often violin aha sniff really whose",
  createdAt: new Date("2026-05-10T22:59:19.371Z"),
  updatedAt: new Date("2026-06-06T16:25:01.402Z"),
  voidedAt: new Date("2026-08-12T02:52:29.480Z"),
  accountingEffects: [
    {
      treasuryMovementId: "51ca1e10-51c7-434c-9065-486ff51b984a",
      balanceType: "safe",
      balanceId: "ed10aaa6-7d76-44e2-a072-ccda03a6ced7",
      amount: 80353,
      currency: "ARS",
    },
  ],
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
| `accountingEffects`                                                                                                                | *any*[]                                                                                                                            | :heavy_check_mark:                                                                                                                 | N/A                                                                                                                                |