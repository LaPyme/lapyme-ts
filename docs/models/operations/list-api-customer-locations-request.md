# ListApiCustomerLocationsRequest

## Example Usage

```typescript
import { ListApiCustomerLocationsRequest } from "lapyme/models/operations";

let value: ListApiCustomerLocationsRequest = {
  customerId: "f41b924b-97ee-4bdd-bc6e-5a938faf1eff",
};
```

## Fields

| Field                         | Type                          | Required                      | Description                   |
| ----------------------------- | ----------------------------- | ----------------------------- | ----------------------------- |
| `customerId`                  | *string*                      | :heavy_check_mark:            | ID del cliente                |
| `includeInactive`             | *boolean*                     | :heavy_minus_sign:            | Incluye sucursales archivadas |