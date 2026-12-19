# ApiSharedObjecte13a3d14e0

Datos del comprobante. document.due_date es el vencimiento operativo de la venta.

## Example Usage

```typescript
import { ApiSharedObjecte13a3d14e0 } from "lapyme/models";

let value: ApiSharedObjecte13a3d14e0 = {
  semanticCategory: "invoice",
  file: {
    status: "pending",
    url: null,
  },
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `semanticCategory`                                                                                                              | [models.ApiSharedEnumfc2a6537a3](../models/api-shared-enumfc2a6537a3.md)                                                        | :heavy_check_mark:                                                                                                              | Categoría del comprobante. `invoice`: factura u otro comprobante. `credit_note`: nota de crédito. `debit_note`: nota de débito. |
| `file`                                                                                                                          | [models.ApiSharedObject9c9e4b0e0d](../models/api-shared-object9c9e4b0e0d.md)                                                    | :heavy_check_mark:                                                                                                              | Document availability. The URL requires bearer authentication and never contains a storage path or signed query string.         |
| `additionalProperties`                                                                                                          | Record<string, *any*>                                                                                                           | :heavy_minus_sign:                                                                                                              | N/A                                                                                                                             |