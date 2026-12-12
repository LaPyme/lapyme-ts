# ApiRemitoListResponseData

## Example Usage

```typescript
import { ApiRemitoListResponseData } from "lapyme/models";

let value: ApiRemitoListResponseData = {
  id: "65980d77-47f7-4241-a7e3-f9e89a2f467c",
  number: "<value>",
  date: new Date("2026-08-07"),
  customer: {
    id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
    name: null,
  },
  customerLocationId: "58ba8144-dd93-4a21-af8b-c83b4023e89b",
  customerLocation: {
    id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
    name: "<value>",
  },
  origin: {
    type: "custom",
  },
  created: new Date("2024-05-14T23:36:15.561Z"),
};
```

## Fields

| Field                                                                                                                                               | Type                                                                                                                                                | Required                                                                                                                                            | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `object`                                                                                                                                            | *"remito"*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                  | N/A                                                                                                                                                 |
| `id`                                                                                                                                                | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `number`                                                                                                                                            | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `date`                                                                                                                                              | [Date](../types/rfcdate.md)                                                                                                                         | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `customer`                                                                                                                                          | [models.ApiSharedObject5e70e1df84](../models/api-shared-object5e70e1df84.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `customerLocationId`                                                                                                                                | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | Sucursal del cliente del comprobante, o null si no tiene.                                                                                           |
| `customerLocation`                                                                                                                                  | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md)                                                                        | :heavy_check_mark:                                                                                                                                  | Nombre de la sucursal del cliente. Puede estar archivada; los datos completos están en GET /api/v1/customers/{customer_id}/locations/{location_id}. |
| `origin`                                                                                                                                            | *models.ApiRemitoListResponseOrigin*                                                                                                                | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `created`                                                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |