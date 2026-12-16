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
  sources: [
    {
      customerId: "32829b8a-93d6-442c-a9d9-ec2927b680de",
      code: "<value>",
      name: "<value>",
      taxId: "<id>",
      mode: "duplicate",
      locationName: "<value>",
      documentCounts: {
        "key": 781238,
        "key1": 24989,
        "key2": 875619,
      },
      balance: {
        ars: 335843,
        usd: 919844,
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
          differences: [],
        },
      ],
    },
  ],
  locations: [],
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
| `sources`                                                                                    | [models.ApiCustomerMergeResponseSource1](../models/api-customer-merge-response-source1.md)[] | :heavy_check_mark:                                                                           | N/A                                                                                          |
| `locations`                                                                                  | [models.Location](../models/location.md)[]                                                   | :heavy_check_mark:                                                                           | N/A                                                                                          |