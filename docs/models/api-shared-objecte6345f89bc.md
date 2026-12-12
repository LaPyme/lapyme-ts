# ApiSharedObjecte6345f89bc

## Example Usage

```typescript
import { ApiSharedObjecte6345f89bc } from "lapyme/models";

let value: ApiSharedObjecte6345f89bc = {
  object: "customer_location",
  id: "b477409e-9a99-413a-8c29-7a94e5fc86bd",
  customerId: "fcecca84-a8c9-4080-9bfe-6ae07ced06f4",
  name: "<value>",
  country: "New Zealand",
  province: "<value>",
  city: "Janaport",
  address: "738 Woodside Road",
  apartment: "<value>",
  postalCode: "78893",
  deliveryAddress: "<value>",
  deliveryCarrier: null,
  email: "Robb.Walter@hotmail.com",
  phone: "(276) 248-6248",
  isActive: true,
  createdAt: new Date("2025-03-28T12:41:26.961Z"),
  updatedAt: new Date("2026-11-17T15:07:10.970Z"),
};
```

## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `object`                                                                                      | *"customer_location"*                                                                         | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `id`                                                                                          | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `customerId`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `name`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | Nombre de la sucursal, único por cliente sin distinguir mayúsculas.                           |
| `country`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `province`                                                                                    | *string*                                                                                      | :heavy_check_mark:                                                                            | Código de provincia, como en clientes.                                                        |
| `city`                                                                                        | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `address`                                                                                     | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `apartment`                                                                                   | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `postalCode`                                                                                  | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `deliveryAddress`                                                                             | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `deliveryCarrier`                                                                             | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `email`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `phone`                                                                                       | *string*                                                                                      | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `isActive`                                                                                    | *boolean*                                                                                     | :heavy_check_mark:                                                                            | false: archivada. Sigue en los comprobantes que ya la usan y sale de los selectores.          |
| `createdAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |
| `updatedAt`                                                                                   | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) | :heavy_check_mark:                                                                            | N/A                                                                                           |