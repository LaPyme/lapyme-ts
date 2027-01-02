# DeleteApiDiscountResponse

## Example Usage

```typescript
import { DeleteApiDiscountResponse } from "lapyme/models/operations";

let value: DeleteApiDiscountResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "discount",
      id: "97c7158b-f09e-44dd-bb3f-315d1a843813",
      deleted: true,
    },
  },
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                | Record<string, *string*[]>                                                                               | :heavy_check_mark:                                                                                       | N/A                                                                                                      |
| `result`                                                                                                 | [operations.DeleteApiDiscountResponseBody](../../models/operations/delete-api-discount-response-body.md) | :heavy_check_mark:                                                                                       | N/A                                                                                                      |