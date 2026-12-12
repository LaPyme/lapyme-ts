# ApiCustomerMergeResponseSource1

## Example Usage

```typescript
import { ApiCustomerMergeResponseSource1 } from "lapyme/models";

let value: ApiCustomerMergeResponseSource1 = {
  customerId: "74b6f3ea-257b-4328-add4-6e517364e8d3",
  code: "<value>",
  name: "<value>",
  taxId: "<id>",
  mode: "location",
  locationName: "<value>",
  documentCounts: {
    "key": 128713,
    "key1": 472452,
    "key2": 722382,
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
  existingLocations: [],
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `customerId`                                                                   | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `code`                                                                         | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `name`                                                                         | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `taxId`                                                                        | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `mode`                                                                         | [models.ApiSharedEnum584435e0d2](../models/api-shared-enum584435e0d2.md)       | :heavy_check_mark:                                                             | N/A                                                                            |
| `locationName`                                                                 | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `documentCounts`                                                               | Record<string, *number*>                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `balance`                                                                      | [models.ApiSharedObjectb5303cee10](../models/api-shared-objectb5303cee10.md)   | :heavy_check_mark:                                                             | N/A                                                                            |
| `differences`                                                                  | [models.ApiSharedObject781ce50292](../models/api-shared-object781ce50292.md)[] | :heavy_check_mark:                                                             | N/A                                                                            |
| `existingLocations`                                                            | [models.ExistingLocation](../models/existing-location.md)[]                    | :heavy_check_mark:                                                             | N/A                                                                            |