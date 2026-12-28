# ApiPurchaseOrderListResponseData

## Example Usage

```typescript
import { ApiPurchaseOrderListResponseData } from "lapyme/models";

let value: ApiPurchaseOrderListResponseData = {
  object: "purchase_order",
  id: "5ce8915c-8e19-48af-af9b-e1f0e6b9f626",
  orderNumber: 752804,
  formattedOrderNumber: "<value>",
  status: "cancelled",
  orderDate: new Date("2025-04-23"),
  expectedDate: new Date("2026-07-23"),
  currency: "Solomon Islands Dollar",
  locationId: "894107c6-9312-44d3-a149-e7d15d8e56d6",
  supplier: {
    id: "73701df9-cc25-4f39-89d3-0ecc1c8cf71d",
    name: "<value>",
  },
  warehouse: null,
  createdAt: new Date("2025-06-02T14:51:05.696Z"),
  tags: [
    {
      object: "tag",
      id: "b6e29039-6b35-4a8c-8a83-53449182ecbb",
      scope: "purchase",
      name: "<value>",
      slug: "<value>",
      color: "violet",
      description: "loftily lest design yuck darn into annex righteously",
      archivedAt: new Date("2025-04-27T20:44:28.354Z"),
      createdAt: new Date("2024-09-19T07:37:12.693Z"),
      updatedAt: new Date("2026-12-13T22:27:57.047Z"),
    },
  ],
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
| `supplier`                                                                                    | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouse`                                                                                   | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `tags`                                                                                        | [models.ApiSharedObjected3905a55b](../models/api-shared-objected3905a55b.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |