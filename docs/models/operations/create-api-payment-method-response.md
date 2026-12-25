# CreateApiPaymentMethodResponse

## Example Usage

```typescript
import { CreateApiPaymentMethodResponse } from "lapyme/models/operations";

let value: CreateApiPaymentMethodResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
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
    },
    warnings: [],
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `headers`                                                                                   | Record<string, *string*[]>                                                                  | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `result`                                                                                    | [models.ApiPaymentMethodCreateResponse](../../models/api-payment-method-create-response.md) | :heavy_check_mark:                                                                          | N/A                                                                                         |