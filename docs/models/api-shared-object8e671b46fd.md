# ApiSharedObject8e671b46fd

## Example Usage

```typescript
import { ApiSharedObject8e671b46fd } from "lapyme/models";

let value: ApiSharedObject8e671b46fd = {
  object: "purchase_order",
  id: "6fd33a15-d1be-458e-b2c8-1aa5a001e32c",
  orderNumber: 380961,
  formattedOrderNumber: "<value>",
  status: "cancelled",
  orderDate: new Date("2026-03-04"),
  expectedDate: new Date("2025-09-01"),
  currency: "CFA Franc BCEAO",
  locationId: "95cee40a-b4b4-4a8d-b29a-d0d40b57af3b",
  supplier: {
    id: "e2951002-ed78-4cdc-b6db-24bd753fe994",
    name: "<value>",
    description: "duh even woot furiously injunction whenever why boohoo",
    email: "Hassie_Heaney@gmail.com",
    phone: "1-752-890-8078",
    taxIdType: "<value>",
    taxId: "<id>",
    taxCategory: "<value>",
    paymentTermDays: 968466,
    address: "850 Jaskolski Neck",
    apartment: "<value>",
    city: "Yasminestead",
    province: "<value>",
    postalCode: "67918",
  },
  warehouse: {
    id: "5a5a230f-54b7-4c50-a54e-0c81569cfd6d",
    name: "<value>",
  },
  createdAt: new Date("2024-12-19T13:02:28.934Z"),
  tags: [],
  warehouseId: "250cc29f-990f-4193-bd39-79e62d4ede33",
  notes: null,
  items: [],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"purchase_order"*                                                                            | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `orderNumber`                                                                                 | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `formattedOrderNumber`                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `status`                                                                                      | [models.ApiSharedEnumf2073aa092](../models/api-shared-enumf2073aa092.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `orderDate`                                                                                   | [Date](../types/rfcdate.md)                                                                   | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `expectedDate`                                                                                | [Date](../types/rfcdate.md)                                                                   | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `currency`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `locationId`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | Sucursal de la orden de compra. null cuando no tiene sucursal.                                |
| `supplier`                                                                                    | [models.ApiSharedObjectf914164780](../models/api-shared-objectf914164780.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouse`                                                                                   | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `tags`                                                                                        | [models.ApiSharedObjected3905a55b](../models/api-shared-objected3905a55b.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouseId`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `notes`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `items`                                                                                       | [models.ApiSharedObject8bb5f122e6](../models/api-shared-object8bb5f122e6.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |