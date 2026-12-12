# ApiCustomerMergeResponse

## Example Usage

```typescript
import { ApiCustomerMergeResponse } from "lapyme/models";

let value: ApiCustomerMergeResponse = {
  requestId: "<id>",
  data: {
    object: "customer_merge_preview",
    targetCustomerId: "e05f6e87-4036-43d4-8576-08ea7ad49450",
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
    becomesSupplier: false,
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
  },
};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `requestId`                                | *string*                                   | :heavy_check_mark:                         | N/A                                        |
| `data`                                     | *models.ApiCustomerMergeResponseDataUnion* | :heavy_check_mark:                         | N/A                                        |