# CreateApiCustomerMergeResponse

## Example Usage

```typescript
import { CreateApiCustomerMergeResponse } from "lapyme/models/operations";

let value: CreateApiCustomerMergeResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "customer_merge_preview",
      targetCustomerId: "6d465afb-376d-47fc-84b7-444948c84259",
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
      locations: [
        {
          name: "<value>",
          status: "new",
          isActive: false,
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `headers`                                                                      | Record<string, *string*[]>                                                     | :heavy_check_mark:                                                             | N/A                                                                            |
| `result`                                                                       | [models.ApiCustomerMergeResponse](../../models/api-customer-merge-response.md) | :heavy_check_mark:                                                             | N/A                                                                            |