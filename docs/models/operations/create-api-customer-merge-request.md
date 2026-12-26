# CreateApiCustomerMergeRequest

## Example Usage

```typescript
import { CreateApiCustomerMergeRequest } from "lapyme/models/operations";

let value: CreateApiCustomerMergeRequest = {
  idempotencyKey: "<value>",
  body: {
    targetCustomerId: "59511174-b80f-4700-9b90-b436dfa9bb8b",
    sources: [],
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `idempotencyKey`                                                             | *string*                                                                     | :heavy_check_mark:                                                           | Clave estable para deduplicar reintentos de la misma operación.              |
| `body`                                                                       | [models.ApiCustomerMergeRequest](../../models/api-customer-merge-request.md) | :heavy_check_mark:                                                           | N/A                                                                          |