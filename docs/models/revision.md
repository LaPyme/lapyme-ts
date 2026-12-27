# Revision

## Example Usage

```typescript
import { Revision } from "lapyme/models";

let value: Revision = {
  version: 678984,
  operation: "delete",
  revisedAt: new Date("2024-08-12T12:31:12.890Z"),
  revisedBy: "d5acbde3-b31d-48cb-a7a3-815fcf2fdbbc",
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `version`                                                                                     | *number*                                                                                      | :heavy_check_mark:                                                                            | Versión que este cambio reemplazó.                                                            |
| `operation`                                                                                   | [models.Operation](../models/operation.md)                                                    | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `revisedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | Momento del cambio.                                                                           |
| `revisedBy`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | Usuario que hizo el cambio. null si no quedó registrado.                                      |