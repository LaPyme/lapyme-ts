# ApiQuoteListResponseData

## Example Usage

```typescript
import { ApiQuoteListResponseData } from "lapyme/models";

let value: ApiQuoteListResponseData = {
  object: "quote",
  id: "43244f16-128a-410e-b330-1b15e0abb774",
  number: 472599,
  formattedNumber: "<value>",
  customerId: "b72c83ab-4cd9-433d-b163-5351aa9bb204",
  customerLocationId: "4cd65de9-3d63-4ee2-a1ce-e13240877d1a",
  currency: "ARS",
  status: "converted",
  convertedSaleId: "2ac8ada2-0df3-40b3-95f5-393c64bc0dc1",
  reservation: {
    status: "active",
    reservedThroughDate: new Date("2026-05-26"),
  },
  itemsCount: 416820,
  subtotal: 222686,
  taxAmount: 98447,
  discountAmount: 907640,
  discountPercentage: 2995.58,
  total: 942989,
  createdAt: new Date("2026-08-24T06:40:31.221Z"),
  updatedAt: new Date("2024-03-16T17:46:48.770Z"),
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `object`                                                                                                       | *"quote"*                                                                                                      | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `id`                                                                                                           | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `number`                                                                                                       | *number*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `formattedNumber`                                                                                              | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `customerId`                                                                                                   | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `customerLocationId`                                                                                           | *string*                                                                                                       | :heavy_check_mark:                                                                                             | Sucursal del cliente del comprobante, o null si no tiene.                                                      |
| `currency`                                                                                                     | [models.ApiSharedEnumffb4886f2b](../models/api-shared-enumffb4886f2b.md)                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `status`                                                                                                       | [models.ApiSharedEnumfbc137f7cc](../models/api-shared-enumfbc137f7cc.md)                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `convertedSaleId`                                                                                              | *string*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `reservation`                                                                                                  | [models.ApiSharedObjectc82a2ff2d4](../models/api-shared-objectc82a2ff2d4.md)                                   | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `itemsCount`                                                                                                   | *number*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `subtotal`                                                                                                     | *number*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `taxAmount`                                                                                                    | *number*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `discountAmount`                                                                                               | *number*                                                                                                       | :heavy_check_mark:                                                                                             | Descuento global aplicado, en centavos.                                                                        |
| `discountPercentage`                                                                                           | *number*                                                                                                       | :heavy_check_mark:                                                                                             | Porcentaje del descuento global tal como se cargó. null si el descuento es un importe fijo o no hay descuento. |
| `total`                                                                                                        | *number*                                                                                                       | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `createdAt`                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `updatedAt`                                                                                                    | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)                  | :heavy_check_mark:                                                                                             | N/A                                                                                                            |