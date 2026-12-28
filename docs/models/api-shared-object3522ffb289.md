# ApiSharedObject3522ffb289

## Example Usage

```typescript
import { ApiSharedObject3522ffb289 } from "lapyme/models";

let value: ApiSharedObject3522ffb289 = {
  productId: "11300e48-efd7-4eac-89f3-3e7ca6842007",
  lots: [
    {},
  ],
};
```

## Fields

| Field                                                                                                                             | Type                                                                                                                              | Required                                                                                                                          | Description                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `productId`                                                                                                                       | *string*                                                                                                                          | :heavy_check_mark:                                                                                                                | N/A                                                                                                                               |
| `lots`                                                                                                                            | [models.ApiSharedObjectd262209f92](../models/api-shared-objectd262209f92.md)[]                                                    | :heavy_check_mark:                                                                                                                | Select an inventory number by code or lot_id. Serial quantity is one. Existing lot attributes may accompany an inbound selection. |