# CreateApiCustomerLocationRequest

## Example Usage

```typescript
import { CreateApiCustomerLocationRequest } from "lapyme/models/operations";

let value: CreateApiCustomerLocationRequest = {
  idempotencyKey: "<value>",
  customerId: "cb1b51b0-0378-4cb3-bba1-154b11958cc4",
  body: {
    name: "<value>",
  },
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                | *string*                                                                                        | :heavy_check_mark:                                                                              | Clave estable para deduplicar reintentos de la misma operación.                                 |
| `customerId`                                                                                    | *string*                                                                                        | :heavy_check_mark:                                                                              | ID del cliente                                                                                  |
| `body`                                                                                          | [models.ApiCustomerLocationCreateRequest](../../models/api-customer-location-create-request.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |