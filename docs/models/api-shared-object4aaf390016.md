# ApiSharedObject4aaf390016

Presente en `INSUFFICIENT_STOCK`: la venta se guardó y dejó el producto con stock negativo en ese depósito. `stock_after` es el stock disponible que quedó.

## Example Usage

```typescript
import { ApiSharedObject4aaf390016 } from "lapyme/models";

let value: ApiSharedObject4aaf390016 = {
  productId: "fd45804f-ca2e-4d8b-b467-2b3bc780e39b",
  warehouseId: "6c949882-81b7-4214-a470-1a1224227756",
  stockAfter: 986.95,
};
```

## Fields

| Field              | Type               | Required           | Description        |
| ------------------ | ------------------ | ------------------ | ------------------ |
| `productId`        | *string*           | :heavy_check_mark: | N/A                |
| `warehouseId`      | *string*           | :heavy_check_mark: | N/A                |
| `stockAfter`       | *number*           | :heavy_check_mark: | N/A                |