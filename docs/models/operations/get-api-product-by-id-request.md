# GetApiProductByIdRequest

## Example Usage

```typescript
import { GetApiProductByIdRequest } from "lapyme/models/operations";

let value: GetApiProductByIdRequest = {
  productId: "38f4ad8b-3097-4cef-8a14-7447a2ca35da",
};
```

## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `productId`                                                                   | *string*                                                                      | :heavy_check_mark:                                                            | ID del producto                                                               |
| `include`                                                                     | [models.ApiSharedEnum74489fa41e](../../models/api-shared-enum74489fa41e.md)[] | :heavy_minus_sign:                                                            | Usá metafields para leer los valores tipados del producto y de la variante.   |