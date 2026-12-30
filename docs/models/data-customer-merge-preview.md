# DataCustomerMergePreview

## Example Usage

```typescript
import { DataCustomerMergePreview } from "lapyme/models";

let value: DataCustomerMergePreview = {
  object: "customer_merge_preview",
  targetCustomerId: "6441ceb8-9c65-4123-a06e-168ebc2162b8",
  targetName: "<value>",
  targetLocationName: "<value>",
  balanceBefore: {
    ars: 623984,
    usd: 28248,
  },
  balanceAfter: {
    ars: 173554,
    usd: 473851,
  },
  becomesSupplier: true,
  adoptedSupplierLeadTimeDays: 365414,
  sources: [
    {
      customerId: "6631ae5e-695b-4b24-ab56-b7c7f04231cf",
      code: "<value>",
      name: "<value>",
      taxId: "<id>",
      mode: "location",
      locationName: "<value>",
      documentCounts: {
        "key": 742914,
        "key1": 962232,
      },
      balance: {
        ars: 882688,
        usd: 951317,
      },
      differences: [
        {
          field: "<value>",
          targetValue: "<value>",
          sourceValue: "<value>",
        },
      ],
      existingLocations: [
        {
          name: "<value>",
          joinsExisting: false,
          differences: [
            {
              field: "<value>",
              targetValue: "<value>",
              sourceValue: "<value>",
            },
          ],
        },
      ],
    },
  ],
  locations: [
    {
      name: "<value>",
      status: "existing",
      isActive: false,
    },
  ],
};
```

## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `object`                                                                                     | *"customer_merge_preview"*                                                                   | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `targetCustomerId`                                                                           | *string*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `targetName`                                                                                 | *string*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `targetLocationName`                                                                         | *string*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `balanceBefore`                                                                              | [models.ApiSharedObjectb5303cee10](../models/api-shared-objectb5303cee10.md)                 | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `balanceAfter`                                                                               | [models.ApiSharedObjectb5303cee10](../models/api-shared-objectb5303cee10.md)                 | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `becomesSupplier`                                                                            | *boolean*                                                                                    | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `adoptedSupplierLeadTimeDays`                                                                | *number*                                                                                     | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `sources`                                                                                    | [models.ApiCustomerMergeResponseSource1](../models/api-customer-merge-response-source1.md)[] | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `locations`                                                                                  | [models.Location](../models/location.md)[]                                                   | :heavy_check_mark:                                                                           | N/A                                                                                          |