# ApiSharedObject623d3b0eb0

## Example Usage

```typescript
import { ApiSharedObject623d3b0eb0 } from "lapyme/models";

let value: ApiSharedObject623d3b0eb0 = {
  object: "order_preparation",
  id: "af429f39-6ae8-4aa3-a1ac-277474c83d80",
  orderId: "8b29378a-92bd-49ed-b15a-557e07fc61a5",
  preparedAt: new Date("2024-01-05T14:17:04.186Z"),
  warehouseName: "<value>",
  deliveryMethod: "shipping",
  remitoDeliveryId: "ed1d879d-2dc6-4ab6-8e2b-2dc035e1b181",
  formattedRemitoNumber: "<value>",
  lines: [
    {
      id: "e2f04b2f-8990-4628-80d3-3b2827338a21",
      orderLineId: "38dd2ffa-4c49-4d07-b290-dad15bcf9b78",
      productId: "e7a5f948-34c7-43c7-9883-060ad9d409bd",
      productName: "<value>",
      sku: "<value>",
      variantOptions: {
        "key": "<value>",
      },
      optionNames: [],
      quantity: 805.95,
      orderedQuantity: 2181.01,
      unitPrice: 164224,
      discountPercentage: 3394.77,
    },
  ],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"order_preparation"*                                                                         | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `orderId`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `preparedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouseName`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `deliveryMethod`                                                                              | [models.ApiSharedEnumcc76b6d63a](../models/api-shared-enumcc76b6d63a.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `remitoDeliveryId`                                                                            | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `formattedRemitoNumber`                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lines`                                                                                       | [models.ApiSharedObjecta83bae2379](../models/api-shared-objecta83bae2379.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |