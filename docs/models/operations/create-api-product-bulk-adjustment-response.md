# CreateApiProductBulkAdjustmentResponse

## Example Usage

```typescript
import { CreateApiProductBulkAdjustmentResponse } from "lapyme/models/operations";

let value: CreateApiProductBulkAdjustmentResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      productBulkAdjustment: {
        object: "product_bulk_adjustment",
        status: "completed",
        updated: 415247,
        skipped: 157350,
        skippedByReason: {},
      },
    },
    warnings: [
      "<value 1>",
      "<value 2>",
    ],
  },
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `headers`                                                                                       | Record<string, *string*[]>                                                                      | :heavy_check_mark:                                                                              | N/A                                                                                             |
| `result`                                                                                        | [models.ApiProductBulkAdjustmentResponse](../../models/api-product-bulk-adjustment-response.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |