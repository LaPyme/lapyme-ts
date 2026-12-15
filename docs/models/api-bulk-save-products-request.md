# ApiBulkSaveProductsRequest

## Example Usage

```typescript
import { ApiBulkSaveProductsRequest } from "lapyme/models";

let value: ApiBulkSaveProductsRequest = {
  items: [
    {
      unitOfMeasure: "07",
      kind: "update",
      productId: "f65b9623-d01d-48c0-b989-57aeb7ff06d4",
    },
  ],
};
```

## Fields

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `items`                                        | *models.ApiBulkSaveProductsRequestItemUnion*[] | :heavy_check_mark:                             | N/A                                            |