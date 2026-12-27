# Preparation

## Example Usage

```typescript
import { Preparation } from "lapyme/models";

let value: Preparation = {
  object: "order_preparation",
  id: "51d90f69-eb25-4662-bb0d-369b155b7ca0",
  preparedAt: new Date("2026-02-21T23:33:15.605Z"),
  warehouseName: "<value>",
  deliveryMethod: "local_delivery",
  remitoDeliveryId: "f64bebe6-1e66-4e9f-bc56-e9c3bdcc1d55",
  formattedRemitoNumber: "<value>",
  lines: [],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"order_preparation"*                                                                         | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `preparedAt`                                                                                  | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouseName`                                                                               | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `deliveryMethod`                                                                              | [models.ApiSharedEnumcc76b6d63a](../models/api-shared-enumcc76b6d63a.md)                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `remitoDeliveryId`                                                                            | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `formattedRemitoNumber`                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `lines`                                                                                       | [models.ApiSharedObjecta83bae2379](../models/api-shared-objecta83bae2379.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |