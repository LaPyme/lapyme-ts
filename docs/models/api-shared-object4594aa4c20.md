# ApiSharedObject4594aa4c20

Al actualizar, si se omite, se conserva la reserva activa y su fecha; enabled false la libera.

## Example Usage

```typescript
import { ApiSharedObject4594aa4c20 } from "lapyme/models";

let value: ApiSharedObject4594aa4c20 = {
  enabled: false,
};
```

## Fields

| Field                       | Type                        | Required                    | Description                 |
| --------------------------- | --------------------------- | --------------------------- | --------------------------- |
| `enabled`                   | *boolean*                   | :heavy_check_mark:          | N/A                         |
| `reservedThroughDate`       | [Date](../types/rfcdate.md) | :heavy_minus_sign:          | N/A                         |