# ApiSharedObjectdbd66d88ca

## Example Usage

```typescript
import { ApiSharedObjectdbd66d88ca } from "lapyme/models";

let value: ApiSharedObjectdbd66d88ca = {};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `categoryId`                                               | *string*                                                   | :heavy_minus_sign:                                         | Every product of the category and of its subcategories.    |
| `tagId`                                                    | *string*                                                   | :heavy_minus_sign:                                         | Every product with this product tag.                       |
| `variantGroupId`                                           | *string*                                                   | :heavy_minus_sign:                                         | The product with all its variants (variant_group_id).      |
| `productId`                                                | *string*                                                   | :heavy_minus_sign:                                         | One product or one variant: the id that /products returns. |