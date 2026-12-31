# VoidApiFundsTransferResponse

## Example Usage

```typescript
import { VoidApiFundsTransferResponse } from "lapyme/models/operations";

let value: VoidApiFundsTransferResponse = {
  headers: {},
  result: {
    requestId: "<id>",
    data: {
      object: "funds_transfer",
      id: "423562d2-e53d-49a7-aef7-804550a60f4f",
      voidedAt: new Date("2026-07-27T01:35:42.108Z"),
    },
  },
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `headers`                                                                               | Record<string, *string*[]>                                                              | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `result`                                                                                | [models.ApiFundsTransferVoidResponse](../../models/api-funds-transfer-void-response.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |