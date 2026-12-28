# ApiPaymentMethodListResponse

## Example Usage

```typescript
import { ApiPaymentMethodListResponse } from "lapyme/models";

let value: ApiPaymentMethodListResponse = {
  requestId: "<id>",
  data: [
    {
      object: "payment_method",
      id: "a6f890e4-944c-4f97-965c-41539acbb1b0",
      name: "<value>",
      icon: "<value>",
      type: "cash",
      bankAccountId: "4cb581bc-b154-48ae-a3e4-2dcb4949e04c",
      supplierSourceBankAccountId: "76d75262-7471-465f-82c0-5d5956b0c122",
      postsSalesToBankAccount: true,
      releaseDays: 344582,
      feePercentage: "<value>",
      feeFixed: 828101,
      requiresReference: false,
      visibility: "purchases",
      isActive: true,
      isDefault: true,
      createdAt: new Date("2025-05-25T13:09:23.021Z"),
      updatedAt: new Date("2026-03-14T15:48:21.241Z"),
    },
  ],
  hasMore: false,
  nextCursor: "<value>",
  object: "list",
  url: "https://unpleasant-pillbox.org/",
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `requestId`                                                                    | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `data`                                                                         | [models.ApiSharedObjectb90df1f339](../models/api-shared-objectb90df1f339.md)[] | :heavy_check_mark:                                                             | N/A                                                                            |
| `hasMore`                                                                      | *boolean*                                                                      | :heavy_check_mark:                                                             | N/A                                                                            |
| `nextCursor`                                                                   | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `object`                                                                       | [models.ApiSharedEnum8d46e1ec20](../models/api-shared-enum8d46e1ec20.md)       | :heavy_check_mark:                                                             | List-envelope discriminator.                                                   |
| `url`                                                                          | *string*                                                                       | :heavy_check_mark:                                                             | Requested list path.                                                           |