# GetApiSupplierResponse

## Example Usage

```typescript
import { GetApiSupplierResponse } from "lapyme/models/operations";

let value: GetApiSupplierResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "supplier",
      id: "24160535-1436-461f-b366-ad154ff8f628",
      name: "<value>",
      companyName: "Erdman LLC",
      description: "yesterday propound admonish um",
      email: "Bailee89@hotmail.com",
      phone: null,
      taxId: "<id>",
      taxIdType: "<value>",
      taxCategory: "<value>",
      paymentTermDays: 686878,
      paymentTermLabel: "<value>",
      paymentTermInstallmentDays: [
        804611,
      ],
      leadTimeDays: 274000,
      isActive: true,
      tags: [],
      defaultAccountId: null,
      country: "Solomon Islands",
      provinceId: "<id>",
      city: "Port Gregoria",
      address: "10809 The Oaks",
      apartment: "<value>",
      postalCode: "65974-4988",
      createdAt: new Date("2025-01-18T11:07:21.778Z"),
      updatedAt: new Date("2026-06-18T07:59:05.302Z"),
    },
  },
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `headers`                                                                        | Record<string, *string*[]>                                                       | :heavy_check_mark:                                                               | N/A                                                                              |
| `result`                                                                         | [models.ApiSupplierDetailResponse](../../models/api-supplier-detail-response.md) | :heavy_check_mark:                                                               | N/A                                                                              |