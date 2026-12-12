# ApiCustomerLocationUpdateRequest

Enviá al menos un campo. Los campos omitidos se conservan.

## Example Usage

```typescript
import { ApiCustomerLocationUpdateRequest } from "lapyme/models";

let value: ApiCustomerLocationUpdateRequest = {};
```

## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `name`                                                             | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `country`                                                          | *string*                                                           | :heavy_minus_sign:                                                 | Si se omite o es null, Argentina.                                  |
| `province`                                                         | *string*                                                           | :heavy_minus_sign:                                                 | Código de provincia, como en clientes.                             |
| `city`                                                             | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `address`                                                          | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `apartment`                                                        | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `postalCode`                                                       | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `deliveryAddress`                                                  | *string*                                                           | :heavy_minus_sign:                                                 | El remito la usa como dirección de entrega; si falta, usa address. |
| `deliveryCarrier`                                                  | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `email`                                                            | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `phone`                                                            | *string*                                                           | :heavy_minus_sign:                                                 | N/A                                                                |
| `isActive`                                                         | *boolean*                                                          | :heavy_minus_sign:                                                 | Enviá false para archivar la sucursal y true para reactivarla.     |