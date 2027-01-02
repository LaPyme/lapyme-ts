# ApiPurchaseListResponseData

## Example Usage

```typescript
import { ApiPurchaseListResponseData } from "lapyme/models";

let value: ApiPurchaseListResponseData = {
  installments: [
    {
      dueDate: new Date("2025-08-10"),
      amount: 116916,
      position: 789198,
      creditAmount: 402203,
      openAmount: 27684,
      settlement: "pending",
      isOverdue: false,
    },
  ],
  nextOpenInstallment: {
    dueDate: new Date("2025-11-20"),
    openAmount: 92845,
  },
  overdueOpenTotal: 283557,
  balanceAboveSchedule: 561841,
  object: "purchase",
  id: "206ff4d5-378e-4899-82f1-211f80d31af3",
  voucherType: "<value>",
  invoiceDate: "<value>",
  accountDate: "<value>",
  dueDate: "<value>",
  total: 450752,
  balance: 424165,
  warehouseId: "48fc62ba-044f-4d4e-aa2b-29db8aaf6c25",
  locationId: "8c5f74be-50ab-4c92-a53e-d9c78cca3201",
  currency: "Seychelles Rupee",
  exchangeRate: "<value>",
  supplierInvoiceNumber: "<value>",
  createdAt: new Date("2025-12-08T04:18:55.581Z"),
  supplier: {
    id: "7f93151c-c2af-4bda-be93-a2eb1346cf87",
    name: "<value>",
  },
  tags: [
    {
      object: "tag",
      id: "b6e29039-6b35-4a8c-8a83-53449182ecbb",
      scope: "purchase",
      name: "<value>",
      slug: "<value>",
      color: "violet",
      description: "loftily lest design yuck darn into annex righteously",
      archivedAt: new Date("2026-04-28T10:10:03.145Z"),
      createdAt: new Date("2025-09-20T01:52:33.648Z"),
      updatedAt: new Date("2027-12-13T22:51:41.064Z"),
    },
  ],
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `installments`                                                                                | [models.ApiSharedObjectdbfb1c7a37](../models/api-shared-objectdbfb1c7a37.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `nextOpenInstallment`                                                                         | [models.ApiSharedObject1112460e21](../models/api-shared-object1112460e21.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `overdueOpenTotal`                                                                            | *number*                                                                                      | :heavy_check_mark:                                                                            | Saldo vencido, en centavos.                                                                   |
| `balanceAboveSchedule`                                                                        | *number*                                                                                      | :heavy_check_mark:                                                                            | Saldo por encima del cronograma, en centavos.                                                 |
| `object`                                                                                      | *"purchase"*                                                                                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `voucherType`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `invoiceDate`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | Fecha del comprobante en formato YYYY-MM-DD.                                                  |
| `accountDate`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | Fecha contable de la compra en formato YYYY-MM-DD.                                            |
| `dueDate`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | Fecha de vencimiento en formato YYYY-MM-DD.                                                   |
| `total`                                                                                       | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `balance`                                                                                     | *number*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `warehouseId`                                                                                 | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `locationId`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | Sucursal de la compra. null cuando no tiene sucursal.                                         |
| `currency`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `exchangeRate`                                                                                | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `supplierInvoiceNumber`                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | Numero de comprobante del proveedor. Hasta 120 caracteres.                                    |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `supplier`                                                                                    | [models.ApiSharedObject91cc200368](../models/api-shared-object91cc200368.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `tags`                                                                                        | [models.ApiSharedObjected3905a55b](../models/api-shared-objected3905a55b.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |