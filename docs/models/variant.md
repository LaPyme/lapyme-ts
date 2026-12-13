# Variant

## Example Usage

```typescript
import { Variant } from "lapyme/models";

let value: Variant = {
  id: "0c66e405-d0df-4c60-9835-81bb2a849a1b",
  sku: "<value>",
  optionValues: {
    "key": "<value>",
  },
  metafields: [
    {
      key: "<key>",
      value: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `id`                                                                           | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `sku`                                                                          | *string*                                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `optionValues`                                                                 | Record<string, *string*>                                                       | :heavy_check_mark:                                                             | N/A                                                                            |
| `metafields`                                                                   | [models.ApiSharedObject0347948139](../models/api-shared-object0347948139.md)[] | :heavy_check_mark:                                                             | N/A                                                                            |