# DeleteApiDiscountResponseBody

Discount, or the first answer for a repeated Idempotency-Key

## Example Usage

```typescript
import { DeleteApiDiscountResponseBody } from "lapyme/models/operations";

let value: DeleteApiDiscountResponseBody = {
  requestId: "<id>",
  data: {
    object: "discount",
    id: "97c7158b-f09e-44dd-bb3f-315d1a843813",
    deleted: true,
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `requestId`                                                                             | *string*                                                                                | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `data`                                                                                  | [operations.DeleteApiDiscountData](../../models/operations/delete-api-discount-data.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |