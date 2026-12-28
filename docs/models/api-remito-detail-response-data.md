# ApiRemitoDetailResponseData

## Example Usage

```typescript
import { ApiRemitoDetailResponseData } from "lapyme/models";

let value: ApiRemitoDetailResponseData = {
  id: "07c594ab-fdb0-467f-83d3-bdd652bfac78",
  number: "<value>",
  date: new Date("2024-01-10"),
  customer: {
    id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
    name: null,
  },
  customerLocationId: "8e55f32b-9c93-407a-876c-9965865f6274",
  customerLocation: {
    id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
    name: "<value>",
  },
  origin: {
    type: "custom",
  },
  created: new Date("2025-04-09T14:25:24.541Z"),
  issuer: {
    legalName: "<value>",
    taxId: "<id>",
    taxIdType: "<value>",
    taxCategory: "<value>",
    address: "63932 Emile Branch",
    apartment: "<value>",
    city: "New Kale",
    province: "<value>",
    postalCode: "55214-3670",
    phone: "(742) 340-9188 x225",
    grossIncomeTaxAmount: "<value>",
    activitiesStartedAt: "<value>",
  },
  remitoNumber: 869676,
  pointOfSale: {
    id: "9db51488-94ca-4b41-8f46-87ccc24bf34d",
    number: 623185,
    name: "<value>",
  },
  carrier: "<value>",
  deliveryAddress: "<value>",
  scheduledDate: new Date("2024-05-14"),
  deliveredAt: new Date("2025-03-14T05:36:12.252Z"),
  recipientName: "<value>",
  recipientDni: "<value>",
  driverId: null,
  notes: "<value>",
  items: [
    {
      id: "1844d1d6-5c2b-4f08-ba32-c780a799ef63",
      saleItemId: "2173fd81-aaaf-49b1-94a7-90118e09a189",
      quantity: 1651.53,
      name: null,
      isCustom: true,
      warehouseId: "ad4af163-9c62-45a6-87ca-d81d334065ed",
      product: {
        id: "52ba8129-61a0-43f5-aabf-7a86dbbeb032",
        sku: "<value>",
        name: "<value>",
        optionNames: null,
        variantOptions: {},
        productType: "combo",
        kitUnits: 3323.24,
      },
    },
  ],
  updated: new Date("2024-10-19T09:59:02.298Z"),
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
| `origin`                                                                                                                                            | *models.ApiRemitoDetailResponseOrigin*                                                                                                              | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `created`                                                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `issuer`                                                                                                                                            | [models.ApiSharedObjectd6ec566aaf](../models/api-shared-objectd6ec566aaf.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `remitoNumber`                                                                                                                                      | *number*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `pointOfSale`                                                                                                                                       | [models.ApiSharedObject94c0cab352](../models/api-shared-object94c0cab352.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `carrier`                                                                                                                                           | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `deliveryAddress`                                                                                                                                   | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `scheduledDate`                                                                                                                                     | [Date](../types/rfcdate.md)                                                                                                                         | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `deliveredAt`                                                                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `recipientName`                                                                                                                                     | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `recipientDni`                                                                                                                                      | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `driverId`                                                                                                                                          | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `notes`                                                                                                                                             | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `items`                                                                                                                                             | [models.ApiSharedObject912052d04a](../models/api-shared-object912052d04a.md)[]                                                                      | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `updated`                                                                                                                                           | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |