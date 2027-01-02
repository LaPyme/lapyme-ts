# ApiSharedObjectc645f0beb6

## Example Usage

```typescript
import { ApiSharedObjectc645f0beb6 } from "lapyme/models";

let value: ApiSharedObjectc645f0beb6 = {
  productId: "2e0ff78c-0914-417e-8337-f1b1fe8f96d2",
  lots: [
    {},
  ],
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `productId`                                                                                                            | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `lots`                                                                                                                 | [models.ApiSharedObject2a1917c231](../models/api-shared-object2a1917c231.md)[]                                         | :heavy_check_mark:                                                                                                     | Select an inventory number by code or lot_id. Serial quantity is one. Unavailable outbound codes return line warnings. |