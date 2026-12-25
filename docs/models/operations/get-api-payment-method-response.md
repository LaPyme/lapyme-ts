# GetApiPaymentMethodResponse

## Example Usage

```typescript
import { GetApiPaymentMethodResponse } from "lapyme/models/operations";

let value: GetApiPaymentMethodResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "payment_method",
      id: "97762df2-3408-4f79-9eea-b62850cf60d8",
      name: "<value>",
      icon: null,
      type: "bank_transfer",
      bankAccountId: "a543ada9-6803-4eab-bb56-cde7cdc459cd",
      supplierSourceBankAccountId: "6c23ac39-1214-4804-a0dd-0dbbbf65f1a3",
      postsSalesToBankAccount: true,
      releaseDays: 787793,
      feePercentage: "<value>",
      feeFixed: 12235,
      requiresReference: false,
      visibility: "both",
      isActive: true,
      isDefault: true,
      createdAt: new Date("2024-12-30T16:46:53.753Z"),
      updatedAt: new Date("2024-04-17T15:24:31.590Z"),
    },
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `headers`                                                                                   | Record<string, *string*[]>                                                                  | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `result`                                                                                    | [models.ApiPaymentMethodDetailResponse](../../models/api-payment-method-detail-response.md) | :heavy_check_mark:                                                                          | N/A                                                                                         |