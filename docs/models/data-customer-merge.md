# DataCustomerMerge

## Example Usage

```typescript
import { DataCustomerMerge } from "lapyme/models";

let value: DataCustomerMerge = {
  object: "customer_merge",
  id: "038bca00-fcb4-4a29-a665-4551d668c6fe",
  targetCustomerId: "c2d391ac-eaaa-4304-8954-d438d6e91d13",
  mergedAt: new Date("2025-12-14T16:52:32.161Z"),
  replayed: false,
  sources: [],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"customer_merge"*                                                                            | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `targetCustomerId`                                                                            | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `mergedAt`                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `replayed`                                                                                    | *boolean*                                                                                     | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `sources`                                                                                     | [models.ApiCustomerMergeResponseSource2](../models/api-customer-merge-response-source2.md)[]  | :heavy_check_mark:                                                                            | N/A                                                                                           |