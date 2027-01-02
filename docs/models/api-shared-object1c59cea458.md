# ApiSharedObject1c59cea458

## Example Usage

```typescript
import { ApiSharedObject1c59cea458 } from "lapyme/models";

let value: ApiSharedObject1c59cea458 = {
  source: "<value>",
  externalId: null,
  packId: null,
  account: {
    name: "<value>",
  },
  shipping: {
    id: "<id>",
    method: "<value>",
    logisticType: null,
    labelAvailableOn: new Date("2026-01-20"),
    dispatchBy: new Date("2026-12-01T06:15:05.573Z"),
  },
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `source`                                                                                            | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `externalId`                                                                                        | *string*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `packId`                                                                                            | *string*                                                                                            | :heavy_check_mark:                                                                                  | Número de carrito (pack) de Mercado Libre. Es null si la venta no tiene carrito y en otros canales. |
| `account`                                                                                           | [models.ApiSharedObjectce7cf37b86](../models/api-shared-objectce7cf37b86.md)                        | :heavy_check_mark:                                                                                  | Nombre de usuario de Mercado Libre o de la tienda de Tiendanube.                                    |
| `shipping`                                                                                          | [models.ApiSharedObjectc751cab38d](../models/api-shared-objectc751cab38d.md)                        | :heavy_check_mark:                                                                                  | Envío vinculado más reciente. Es null si la venta todavía no tiene un envío vinculado.              |