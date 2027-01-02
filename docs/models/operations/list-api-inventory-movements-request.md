# ListApiInventoryMovementsRequest

## Example Usage

```typescript
import { ListApiInventoryMovementsRequest } from "lapyme/models/operations";

let value: ListApiInventoryMovementsRequest = {};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `productId`                                                                                | *string*                                                                                   | :heavy_minus_sign:                                                                         | ID de la variante (SKU). Omitilo para consultar toda la organización.                      |
| `warehouseId`                                                                              | *string*                                                                                   | :heavy_minus_sign:                                                                         | Filtra por depósito                                                                        |
| `movementType`                                                                             | [operations.MovementType](../../models/operations/movement-type.md)[]                      | :heavy_minus_sign:                                                                         | Uno o más tipos de movimiento. Podés repetir el parámetro o separar los valores con comas. |
| `createdFrom`                                                                              | [Date](../../types/rfcdate.md)                                                             | :heavy_minus_sign:                                                                         | Fecha inicial inclusive (YYYY-MM-DD, hora de Argentina).                                   |
| `createdTo`                                                                                | [Date](../../types/rfcdate.md)                                                             | :heavy_minus_sign:                                                                         | Fecha final inclusive (YYYY-MM-DD, hora de Argentina).                                     |
| `cursor`                                                                                   | *string*                                                                                   | :heavy_minus_sign:                                                                         | Valor de next_cursor recibido en la respuesta anterior                                     |
| `limit`                                                                                    | *number*                                                                                   | :heavy_minus_sign:                                                                         | Cantidad máxima de resultados por respuesta                                                |