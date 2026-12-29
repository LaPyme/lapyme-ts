# CreateApiDiscountRequest

## Example Usage

```typescript
import { CreateApiDiscountRequest } from "lapyme/models/operations";

let value: CreateApiDiscountRequest = {
  idempotencyKey: "<value>",
  body: {
    name: "<value>",
    kind: "total",
    appliesToAllProducts: false,
    appliesToAllCustomers: true,
    startsOn: new Date("2025-03-23"),
  },
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `idempotencyKey`                                                                                       | *string*                                                                                               | :heavy_check_mark:                                                                                     | Clave estable para deduplicar reintentos de la misma operación.                                        |
| `body`                                                                                                 | [operations.CreateApiDiscountRequestBody](../../models/operations/create-api-discount-request-body.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |