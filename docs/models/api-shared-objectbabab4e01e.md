# ApiSharedObjectbabab4e01e

## Example Usage

```typescript
import { ApiSharedObjectbabab4e01e } from "lapyme/models";

let value: ApiSharedObjectbabab4e01e = {
  id: "aae6bc5b-6456-4702-a05b-470647bbafb9",
  lineNumber: 749340,
  productId: "ea249a86-e47a-494b-b877-5fd01372ab6b",
  productName: "<value>",
  sku: "<value>",
  orderedQuantity: 8679.85,
  allocatedQuantity: 4159.76,
  fulfilledQuantity: 5493.83,
  invoicedQuantity: 3152.94,
  cancelledQuantity: 4293.98,
  unitPrice: 653089,
  taxRateId: 707383,
  discountAmount: 570518,
  discountPercentage: null,
  subtotal: 378426,
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `id`                                                                              | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `lineNumber`                                                                      | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `productId`                                                                       | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `productName`                                                                     | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `sku`                                                                             | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `orderedQuantity`                                                                 | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `allocatedQuantity`                                                               | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `fulfilledQuantity`                                                               | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `invoicedQuantity`                                                                | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `cancelledQuantity`                                                               | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `unitPrice`                                                                       | *number*                                                                          | :heavy_check_mark:                                                                | Precio unitario neto de IVA, también si el pedido se creó con tax_inclusive=true. |
| `taxRateId`                                                                       | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `discountAmount`                                                                  | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `discountPercentage`                                                              | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |
| `subtotal`                                                                        | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               |