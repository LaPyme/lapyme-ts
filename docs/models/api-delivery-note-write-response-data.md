# ApiDeliveryNoteWriteResponseData

## Example Usage

```typescript
import { ApiDeliveryNoteWriteResponseData } from "lapyme/models";

let value: ApiDeliveryNoteWriteResponseData = {
  numberingMode: "managed",
  revision: 710257,
  legalIssuance: {
    id: "e483a906-fff4-4c6d-984c-49bf72fdd6bc",
    talonarioId: "19e08252-4cae-48ce-af51-86ddbd090f69",
    authorizationId: "cb717042-48a8-4d25-b2ad-42f22efd79af",
    number: 949000,
    formattedNumber: "<value>",
    emissionPoint: 208489,
    cai: "<value>",
    expiresOn: new Date("2026-09-28"),
    issuedOn: new Date("2024-08-29"),
    createdAt: new Date("2025-03-27T19:43:20.861Z"),
    createdBy: "0bdfea5f-cffe-481b-8520-0d8e46fd6f93",
    deliveryRevision: 224952,
    voidedAt: new Date("2025-01-30T21:25:14.238Z"),
    voidedBy: "7071c9ba-2a3f-4b89-a5cc-52dcdc803de4",
    voidReason: "<value>",
  },
  object: "delivery_note",
  id: "682dd6a7-1ce0-4713-bbb6-6cd4d9e05226",
  number: "<value>",
  date: new Date("2025-11-16"),
  customer: {
    id: "ef11a53d-2ff0-454b-9a6d-7e55c6543057",
    name: null,
  },
  customerLocationId: "030331c7-6e9f-46f3-9d4a-967d327a7f44",
  customerLocation: {
    id: "7bc9d399-b96f-4d46-a585-35e062e8f21f",
    name: "<value>",
  },
  origin: {
    type: "fulfillment",
    fulfillmentId: "c498ec4d-244e-431d-9af2-ec929ab6e245",
  },
  createdAt: new Date("2026-08-30T19:22:52.187Z"),
  contentHash: "<value>",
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
  eligibleTalonarios: [
    {
      id: "8a66b1d4-cf79-47f5-9a29-d0f7b668e960",
      name: "<value>",
      emissionPoint: 920988,
      nextNumber: 658838,
      layoutRevisionId: "30817058-d450-4426-a258-273f75e66de4",
      cai: "<value>",
      expiresOn: new Date("2026-02-12"),
    },
  ],
  deliveryNoteNumber: 226282,
  pointOfSale: {
    id: "9db51488-94ca-4b41-8f46-87ccc24bf34d",
    number: 623185,
    name: "<value>",
  },
  carrier: "<value>",
  deliveryAddress: "<value>",
  scheduledDate: new Date("2024-10-21"),
  deliveredAt: new Date("2025-10-27T09:42:28.198Z"),
  recipientName: "<value>",
  recipientDocument: "<value>",
  driverId: "7ce72fc7-d3a7-4125-aa87-a487b45091c2",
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
  updatedAt: new Date("2026-01-25T14:40:19.480Z"),
  idempotentReplay: false,
};
```

## Fields

| Field                                                                                                                                               | Type                                                                                                                                                | Required                                                                                                                                            | Description                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `numberingMode`                                                                                                                                     | [models.ApiSharedEnum4b1b5db8e0](../models/api-shared-enum4b1b5db8e0.md)                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `revision`                                                                                                                                          | *number*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `legalIssuance`                                                                                                                                     | [models.ApiSharedObject5a67c4e4e1](../models/api-shared-object5a67c4e4e1.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `object`                                                                                                                                            | *"delivery_note"*                                                                                                                                   | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `id`                                                                                                                                                | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `number`                                                                                                                                            | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `date`                                                                                                                                              | [Date](../types/rfcdate.md)                                                                                                                         | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `customer`                                                                                                                                          | [models.ApiSharedObject5e70e1df84](../models/api-shared-object5e70e1df84.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `customerLocationId`                                                                                                                                | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | Sucursal del cliente del comprobante, o null si no tiene.                                                                                           |
| `customerLocation`                                                                                                                                  | [models.ApiSharedObject8aeeceaf0f](../models/api-shared-object8aeeceaf0f.md)                                                                        | :heavy_check_mark:                                                                                                                                  | Nombre de la sucursal del cliente. Puede estar archivada; los datos completos están en GET /api/v1/customers/{customer_id}/locations/{location_id}. |
| `origin`                                                                                                                                            | *models.ApiDeliveryNoteWriteResponseOrigin*                                                                                                         | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `createdAt`                                                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `contentHash`                                                                                                                                       | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | Huella de los datos de impresión revisados. Enviá este valor como expected_content_hash al emitir un borrador.                                      |
| `issuer`                                                                                                                                            | [models.ApiSharedObjectd6ec566aaf](../models/api-shared-objectd6ec566aaf.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `eligibleTalonarios`                                                                                                                                | [models.ApiSharedObjecte2a101a3b5](../models/api-shared-objecte2a101a3b5.md)[]                                                                      | :heavy_check_mark:                                                                                                                                  | Talonarios vigentes para el borrador y su punto de venta. La hoja propuesta se confirma al emitir.                                                  |
| `deliveryNoteNumber`                                                                                                                                | *number*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `pointOfSale`                                                                                                                                       | [models.ApiSharedObject94c0cab352](../models/api-shared-object94c0cab352.md)                                                                        | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `carrier`                                                                                                                                           | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `deliveryAddress`                                                                                                                                   | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `scheduledDate`                                                                                                                                     | [Date](../types/rfcdate.md)                                                                                                                         | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `deliveredAt`                                                                                                                                       | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `recipientName`                                                                                                                                     | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `recipientDocument`                                                                                                                                 | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `driverId`                                                                                                                                          | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `notes`                                                                                                                                             | *string*                                                                                                                                            | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `items`                                                                                                                                             | [models.ApiSharedObject912052d04a](../models/api-shared-object912052d04a.md)[]                                                                      | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `updatedAt`                                                                                                                                         | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                                                       | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |
| `idempotentReplay`                                                                                                                                  | *boolean*                                                                                                                                           | :heavy_check_mark:                                                                                                                                  | N/A                                                                                                                                                 |