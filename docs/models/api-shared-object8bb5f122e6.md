# ApiSharedObject8bb5f122e6

## Example Usage

```typescript
import { ApiSharedObject8bb5f122e6 } from "lapyme/models";

let value: ApiSharedObject8bb5f122e6 = {
  id: "f539e92c-1b6a-4096-9613-85517b137383",
  orderedQuantity: null,
  receivedQuantity: 739.91,
  expectedUnitCost: null,
  product: {
    id: "44a55b6a-2fe8-41b8-ac36-bd90a3a4f4c6",
    name: "<value>",
    sku: "<value>",
    supplierSku: "<value>",
    productType: "combo",
    variantOptions: {
      "key": "<value>",
    },
    optionNames: [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `id`                                                                         | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `orderedQuantity`                                                            | *number*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `receivedQuantity`                                                           | *number*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `expectedUnitCost`                                                           | *number*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `product`                                                                    | [models.ApiSharedObject43ce409583](../models/api-shared-object43ce409583.md) | :heavy_check_mark:                                                           | N/A                                                                          |