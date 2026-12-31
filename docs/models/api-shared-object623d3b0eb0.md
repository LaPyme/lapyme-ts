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
      id: "6b7723d2-7fc7-4c38-b9fc-801e1893ab8b",
      orderLineId: "7d6c3b0d-dfa7-4ad3-8e56-69396fd8acef",
      productId: "acd9a3b1-31a0-4969-85ba-38358671629d",
      productName: "<value>",
      sku: "<value>",
      variantOptions: {
        "key": "<value>",
        "key1": "<value>",
      },
      optionNames: [
        "<value 1>",
        "<value 2>",
        "<value 3>",
      ],
      quantity: 4484.47,
      orderedQuantity: 9820.7,
      unitPrice: 987454,
      discountPercentage: 1218.28,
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