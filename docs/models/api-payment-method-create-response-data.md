# ApiPaymentMethodCreateResponseData

## Example Usage

```typescript
import { ApiPaymentMethodCreateResponseData } from "lapyme/models";

let value: ApiPaymentMethodCreateResponseData = {
  paymentMethod: {
    object: "payment_method",
    id: "bec89f76-dcdd-4231-98ff-28002ad98b02",
    name: "<value>",
    icon: "<value>",
    type: "check",
    bankAccountId: "efa4d747-0133-4532-8cd1-6fb65b7c80a6",
    supplierSourceBankAccountId: "0f8e15b5-476d-474a-ae36-868c2ec2a11a",
    postsSalesToBankAccount: false,
    releaseDays: 722211,
    feePercentage: "<value>",
    feeFixed: 584603,
    requiresReference: false,
    visibility: "system",
    isActive: true,
    isDefault: true,
    createdAt: new Date("2024-01-13T00:32:20.139Z"),
    updatedAt: new Date("2025-12-04T04:20:51.322Z"),
  },
  idempotentReplay: false,
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `paymentMethod`                                                              | [models.ApiSharedObjectb90df1f339](../models/api-shared-objectb90df1f339.md) | :heavy_check_mark:                                                           | N/A                                                                          |
| `idempotentReplay`                                                           | *boolean*                                                                    | :heavy_check_mark:                                                           | N/A                                                                          |