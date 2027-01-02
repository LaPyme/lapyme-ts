# ApiSupplierCreateResponseData

## Example Usage

```typescript
import { ApiSupplierCreateResponseData } from "lapyme/models";

let value: ApiSupplierCreateResponseData = {
  supplier: {
    object: "supplier",
    id: "fea26d0a-4f2c-43ec-b7c1-14fe91c39c0c",
    name: "<value>",
    companyName: "Wiegand, Nikolaus and Bradtke",
    description: "sightseeing statement waterspout square plumber ah ha",
    email: "Hans79@hotmail.com",
    phone: "(868) 929-4302",
    taxId: "<id>",
    taxIdType: "<value>",
    taxCategory: "<value>",
    paymentTermDays: 138029,
    paymentTermLabel: "<value>",
    paymentTermInstallmentDays: [
      767496,
    ],
    leadTimeDays: 176779,
    isActive: true,
    tags: [],
    defaultAccountId: "13e900d3-a9d9-4665-a812-4d9faf1119c9",
    country: "Belarus",
    provinceId: "<id>",
    city: "Fort Randy",
    address: "348 Rectory Close",
    apartment: "<value>",
    postalCode: "55140",
    createdAt: new Date("2025-04-04T15:36:32.822Z"),
    updatedAt: new Date("2027-10-15T07:25:58.075Z"),
  },
  idempotentReplay: false,
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `supplier`                                                                   | [models.ApiSharedObjectaf1fa4d093](../models/api-shared-objectaf1fa4d093.md) | :heavy_check_mark:                                                           | N/A                                                                          |
| `idempotentReplay`                                                           | *boolean*                                                                    | :heavy_check_mark:                                                           | N/A                                                                          |