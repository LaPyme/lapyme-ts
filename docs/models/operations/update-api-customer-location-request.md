# UpdateApiCustomerLocationRequest

## Example Usage

```typescript
import { UpdateApiCustomerLocationRequest } from "lapyme/models/operations";

let value: UpdateApiCustomerLocationRequest = {
  idempotencyKey: "<value>",
  customerId: "f20996c9-fa23-488a-9745-e53712b4530a",
  locationId: "c193081a-c99a-4cf3-89a4-632b0d6d5a78",
  body: {},
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `idempotencyKey`                                                                                | *string*                                                                                        | :heavy_check_mark:                                                                              | Clave estable para deduplicar reintentos de la misma operación.                                 |
| `customerId`                                                                                    | *string*                                                                                        | :heavy_check_mark:                                                                              | ID del cliente                                                                                  |
| `locationId`                                                                                    | *string*                                                                                        | :heavy_check_mark:                                                                              | ID de la sucursal del cliente                                                                   |
| `body`                                                                                          | [models.ApiCustomerLocationUpdateRequest](../../models/api-customer-location-update-request.md) | :heavy_check_mark:                                                                              | N/A                                                                                             |