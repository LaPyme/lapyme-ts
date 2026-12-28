# ApiSharedObject10105b4b85

## Example Usage

```typescript
import { ApiSharedObject10105b4b85 } from "lapyme/models";

let value: ApiSharedObject10105b4b85 = {
  id: "<id>",
  method: null,
  logisticType: "cross_docking",
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `id`                                                                                                       | *string*                                                                                                   | :heavy_check_mark:                                                                                         | ID del envío en la plataforma.                                                                             |
| `method`                                                                                                   | *string*                                                                                                   | :heavy_check_mark:                                                                                         | Nombre del método de envío tal como se guardó.                                                             |
| `logisticType`                                                                                             | [models.ApiSharedEnumb34cc4d71c](../models/api-shared-enumb34cc4d71c.md)                                   | :heavy_check_mark:                                                                                         | Código logístico de Mercado Libre. Es null para Tiendanube o cuando el método no tiene un código conocido. |