# ApiSharedObjectf35dfc49a9

## Example Usage

```typescript
import { ApiSharedObjectf35dfc49a9 } from "lapyme/models";

let value: ApiSharedObjectf35dfc49a9 = {
  source: null,
  externalId: "<id>",
  packId: "<id>",
  account: {
    name: "<value>",
  },
  shipping: {
    id: "<id>",
    method: "<value>",
    logisticType: "turbo",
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
| `shipping`                                                                                          | [models.ApiSharedObject10105b4b85](../models/api-shared-object10105b4b85.md)                        | :heavy_check_mark:                                                                                  | Envío vinculado más reciente. Es null si la venta todavía no tiene un envío vinculado.              |