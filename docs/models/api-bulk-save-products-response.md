# ApiBulkSaveProductsResponse

## Example Usage

```typescript
import { ApiBulkSaveProductsResponse } from "lapyme/models";

let value: ApiBulkSaveProductsResponse = {
  requestId: "<id>",
  data: {
    results: [],
    idempotentReplay: false,
  },
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `requestId`                                                                                 | *string*                                                                                    | :heavy_check_mark:                                                                          | N/A                                                                                         |
| `data`                                                                                      | [models.ApiBulkSaveProductsResponseData](../models/api-bulk-save-products-response-data.md) | :heavy_check_mark:                                                                          | N/A                                                                                         |