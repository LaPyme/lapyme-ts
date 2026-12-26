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
    adoptedSupplierLeadTimeDays: 367155,
    sources: [],
    locations: [],
  },
};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `requestId`                                | *string*                                   | :heavy_check_mark:                         | N/A                                        |
| `data`                                     | *models.ApiCustomerMergeResponseDataUnion* | :heavy_check_mark:                         | N/A                                        |