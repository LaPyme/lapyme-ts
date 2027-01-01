# VoidApiFundsTransferRequest

## Example Usage

```typescript
import { VoidApiFundsTransferRequest } from "lapyme/models/operations";

let value: VoidApiFundsTransferRequest = {
  fundsTransferId: "9627e0d9-53dd-4f42-a194-698eaa9fe51b",
  idempotencyKey: "<value>",
  body: {},
};
```

## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `fundsTransferId`                                                                     | *string*                                                                              | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `idempotencyKey`                                                                      | *string*                                                                              | :heavy_check_mark:                                                                    | Clave estable para deduplicar reintentos de la misma operación.                       |
| `body`                                                                                | [models.ApiFundsTransferVoidRequest](../../models/api-funds-transfer-void-request.md) | :heavy_check_mark:                                                                    | N/A                                                                                   |