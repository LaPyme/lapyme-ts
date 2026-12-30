# BulkSaveApiProductsRequest

## Example Usage

```typescript
import { BulkSaveApiProductsRequest } from "lapyme/models/operations";

let value: BulkSaveApiProductsRequest = {
  idempotencyKey: "<value>",
  body: {
    items: [],
  },
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                    | *string*                                                                            | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `body`                                                                              | [models.ApiBulkSaveProductsRequest](../../models/api-bulk-save-products-request.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |