# Reservation

Al actualizar, si se omite, se conserva la reserva activa y su fecha; enabled false la libera.

## Example Usage

```typescript
import { Reservation } from "lapyme/models";

let value: Reservation = {
  enabled: false,
};
```

## Fields

| Field                       | Type                        | Required                    | Description                 |
| --------------------------- | --------------------------- | --------------------------- | --------------------------- |
| `enabled`                   | *boolean*                   | :heavy_check_mark:          | N/A                         |
| `reservedThroughDate`       | [Date](../types/rfcdate.md) | :heavy_minus_sign:          | N/A                         |