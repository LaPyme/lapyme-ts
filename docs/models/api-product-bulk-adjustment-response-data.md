# ApiProductBulkAdjustmentResponseData

## Example Usage

```typescript
import { ApiProductBulkAdjustmentResponseData } from "lapyme/models";

let value: ApiProductBulkAdjustmentResponseData = {
  productBulkAdjustment: {
    object: "product_bulk_adjustment",
    status: "completed",
    updated: 415247,
    skipped: 157350,
    skippedByReason: {},
  },
};
```

## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `productBulkAdjustment`                                              | [models.ProductBulkAdjustment](../models/product-bulk-adjustment.md) | :heavy_check_mark:                                                   | N/A                                                                  |