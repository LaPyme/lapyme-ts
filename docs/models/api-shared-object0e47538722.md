# ApiSharedObject0e47538722

## Example Usage

```typescript
import { ApiSharedObject0e47538722 } from "lapyme/models";

let value: ApiSharedObject0e47538722 = {
  productId: "baef5079-3527-4d1d-9794-b450f054efe0",
  quantity: 4633.19,
  unitPrice: 788550,
};
```

## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `productId`                                                                                        | *string*                                                                                           | :heavy_check_mark:                                                                                 | N/A                                                                                                |
| `warehouseId`                                                                                      | *string*                                                                                           | :heavy_minus_sign:                                                                                 | Depósito del producto físico. Se guarda aunque no haya reserva; con reserva activa es obligatorio. |
| `quantity`                                                                                         | *number*                                                                                           | :heavy_check_mark:                                                                                 | N/A                                                                                                |
| `unitPrice`                                                                                        | *number*                                                                                           | :heavy_check_mark:                                                                                 | N/A                                                                                                |
| `discount`                                                                                         | *models.ApiSharedObject0e47538722Discount*                                                         | :heavy_minus_sign:                                                                                 | N/A                                                                                                |