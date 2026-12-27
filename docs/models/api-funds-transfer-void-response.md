# ApiFundsTransferVoidResponse

## Example Usage

```typescript
import { ApiFundsTransferVoidResponse } from "lapyme/models";

let value: ApiFundsTransferVoidResponse = {
  requestId: "<id>",
  data: {
    object: "funds_transfer",
    id: "423562d2-e53d-49a7-aef7-804550a60f4f",
    voidedAt: new Date("2026-07-27T01:35:42.108Z"),
  },
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `requestId`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `data`                                                                                        | [models.ApiFundsTransferVoidResponseData](../models/api-funds-transfer-void-response-data.md) | :heavy_check_mark:                                                                            | N/A                                                                                           |