# BulkSaveApiProductsResponse

## Example Usage

```typescript
import { BulkSaveApiProductsResponse } from "lapyme/models/operations";

let value: BulkSaveApiProductsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      results: [],
      idempotentReplay: false,
    },
  },
};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `headers`                                                                             | Record<string, *string*[]>                                                            | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `result`                                                                              | [models.ApiBulkSaveProductsResponse](../../models/api-bulk-save-products-response.md) | :heavy_check_mark:                                                                    | N/A                                                                                   |