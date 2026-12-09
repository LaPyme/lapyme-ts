# ResultFailed

## Example Usage

```typescript
import { ResultFailed } from "lapyme/models";

let value: ResultFailed = {
  status: "failed",
  error: {
    code: "<value>",
    message: "<value>",
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `status`                                                                     | *"failed"*                                                                   | :heavy_check_mark:                                                           | N/A                                                                          |
| `id`                                                                         | *string*                                                                     | :heavy_minus_sign:                                                           | N/A                                                                          |
| `error`                                                                      | [models.ApiSharedObject76de9df039](../models/api-shared-object76de9df039.md) | :heavy_check_mark:                                                           | N/A                                                                          |