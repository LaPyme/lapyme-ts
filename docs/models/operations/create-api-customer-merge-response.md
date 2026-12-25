# CreateApiCustomerMergeResponse

## Example Usage

```typescript
import { CreateApiCustomerMergeResponse } from "lapyme/models/operations";

let value: CreateApiCustomerMergeResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
    ],
  },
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
      adoptedSupplierLeadTimeDays: 200468,
      sources: [],
      locations: [
        {
          name: "<value>",
          status: "existing",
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