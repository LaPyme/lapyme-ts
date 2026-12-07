# ApiProductVariantSaveRequestVariant

## Example Usage

```typescript
import { ApiProductVariantSaveRequestVariant } from "lapyme/models";

let value: ApiProductVariantSaveRequestVariant = {};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `id`                                                                           | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `optionValues`                                                                 | Record<string, *string*>                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `sku`                                                                          | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `barcode`                                                                      | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `supplierSku`                                                                  | *string*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `cost`                                                                         | *number*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `price`                                                                        | *number*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `promotionalPrice`                                                             | *number*                                                                       | :heavy_minus_sign:                                                             | N/A                                                                            |
| `imageUrl`                                                                     | *string*                                                                       | :heavy_minus_sign:                                                             | External image URL for this variant. Null clears it. Omit to keep it.          |
| `metafields`                                                                   | [models.ApiSharedObject425abe0969](../models/api-shared-object425abe0969.md)[] | :heavy_minus_sign:                                                             | N/A                                                                            |