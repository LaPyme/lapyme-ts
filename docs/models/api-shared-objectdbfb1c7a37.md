# ApiSharedObjectdbfb1c7a37

## Example Usage

```typescript
import { ApiSharedObjectdbfb1c7a37 } from "lapyme/models";

let value: ApiSharedObjectdbfb1c7a37 = {
  dueDate: new Date("2024-04-07"),
  amount: 470311,
  position: 486996,
  creditAmount: 190608,
  openAmount: 125882,
  settlement: "settled",
  isOverdue: true,
};
```

## Fields

| Field                                                                                               | Type                                                                                                | Required                                                                                            | Description                                                                                         |
| --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `dueDate`                                                                                           | [Date](../types/rfcdate.md)                                                                         | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `amount`                                                                                            | *number*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `position`                                                                                          | *number*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `creditAmount`                                                                                      | *number*                                                                                            | :heavy_check_mark:                                                                                  | Crédito de notas de proveedor distribuido proporcionalmente, en centavos de la moneda de la compra. |
| `openAmount`                                                                                        | *number*                                                                                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `settlement`                                                                                        | [models.ApiSharedEnumb8cf45ffb7](../models/api-shared-enumb8cf45ffb7.md)                            | :heavy_check_mark:                                                                                  | N/A                                                                                                 |
| `isOverdue`                                                                                         | *boolean*                                                                                           | :heavy_check_mark:                                                                                  | N/A                                                                                                 |