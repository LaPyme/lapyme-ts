# ApiSharedObjectbce4f0be99

Datos del comprobante. document.due_date es el vencimiento operativo de la venta.

## Example Usage

```typescript
import { ApiSharedObjectbce4f0be99 } from "lapyme/models";

let value: ApiSharedObjectbce4f0be99 = {
  semanticCategory: "invoice",
};
```

## Fields

| Field                                                                                                                           | Type                                                                                                                            | Required                                                                                                                        | Description                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `semanticCategory`                                                                                                              | [models.ApiSharedEnumfc2a6537a3](../models/api-shared-enumfc2a6537a3.md)                                                        | :heavy_check_mark:                                                                                                              | Categoría del comprobante. `invoice`: factura u otro comprobante. `credit_note`: nota de crédito. `debit_note`: nota de débito. |
| `additionalProperties`                                                                                                          | Record<string, *any*>                                                                                                           | :heavy_minus_sign:                                                                                                              | N/A                                                                                                                             |