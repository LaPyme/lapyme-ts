# ApiPurchaseListResponseData

## Example Usage

```typescript
import { ApiPurchaseListResponseData } from "lapyme/models";

let value: ApiPurchaseListResponseData = {
  installments: [
    {
      dueDate: new Date("2024-08-10"),
      amount: 116916,
      position: 789198,
      creditAmount: 402203,
      openAmount: 27684,
      settlement: "pending",
      isOverdue: false,
    },
  ],
  nextOpenInstallment: {
    dueDate: new Date("2024-11-19"),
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
  currency: "Naira",
  exchangeRate: "<value>",
  supplierInvoiceNumber: "<value>",
  createdAt: new Date("2026-04-29T06:18:50.273Z"),
  supplier: {
    id: "74be50ab-c925-43ed-a9c7-8cca32019bd4",
    name: "<value>",
  },
  tags: [],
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
| `currency`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `exchangeRate`                                                                                | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `supplierInvoiceNumber`                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | Numero de comprobante del proveedor. Hasta 120 caracteres.                                    |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `supplier`                                                                                    | [models.ApiSharedObject91cc200368](../models/api-shared-object91cc200368.md)                  | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `tags`                                                                                        | [models.ApiSharedObjected3905a55b](../models/api-shared-objected3905a55b.md)[]                | :heavy_check_mark:                                                                            | N/A                                                                                           |