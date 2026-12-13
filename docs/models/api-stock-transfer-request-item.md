# ApiStockTransferRequestItem

## Example Usage

```typescript
import { ApiStockTransferRequestItem } from "lapyme/models";

let value: ApiStockTransferRequestItem = {
  productId: "d209dfd2-ca29-4a80-b434-f52f09b23428",
  quantity: 449645,
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `lots`                                                                                                                 | [models.ApiSharedObject2a1917c231](../models/api-shared-object2a1917c231.md)[]                                         | :heavy_minus_sign:                                                                                                     | Select an inventory number by code or lot_id. Serial quantity is one. Unavailable outbound codes return line warnings. |
| `componentLots`                                                                                                        | [models.ApiSharedObjectc645f0beb6](../models/api-shared-objectc645f0beb6.md)[]                                         | :heavy_minus_sign:                                                                                                     | N/A                                                                                                                    |
| `productId`                                                                                                            | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `quantity`                                                                                                             | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |