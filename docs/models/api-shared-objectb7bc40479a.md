# ApiSharedObjectb7bc40479a

Configuración de solo lectura. Cambiá estos valores en La Pyme.

## Example Usage

```typescript
import { ApiSharedObjectb7bc40479a } from "lapyme/models";

let value: ApiSharedObjectb7bc40479a = {
  pricesIncludeTax: true,
  quantityDecimalPlaces: 225923,
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `pricesIncludeTax`                                                                                    | *boolean*                                                                                             | :heavy_check_mark:                                                                                    | Indica si los precios de venta base incluyen IVA cuando corresponde. El valor predeterminado es true. |
| `quantityDecimalPlaces`                                                                               | *number*                                                                                              | :heavy_check_mark:                                                                                    | Cantidad máxima de decimales permitidos en las cantidades. El valor predeterminado es 0.              |