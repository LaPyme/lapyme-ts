# Category

## Example Usage

```typescript
import { Category } from "lapyme/models";

let value: Category = {
  id: "d8e8f117-06e7-404c-bf36-f5917625067d",
  name: "<value>",
  parent: {
    id: "060fdce2-939b-4226-9734-18f02e69ca6e",
    name: "<value>",
  },
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `id`                                                                         | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `name`                                                                       | *string*                                                                     | :heavy_check_mark:                                                           | N/A                                                                          |
| `parent`                                                                     | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md) | :heavy_check_mark:                                                           | Categoría madre. Null cuando la categoría no es una subcategoría.            |