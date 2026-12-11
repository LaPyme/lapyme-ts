# ExportDetails

Datos de exportación. Obligatorio para una Factura E (`voucher_type` 19) y no permitido para otros comprobantes. `line_units` indica la unidad de medida de ARCA por renglón facturado (`order_line_id`); los renglones sin unidad usan 7 (unidades).

## Example Usage

```typescript
import { ExportDetails } from "lapyme/models";

let value: ExportDetails = {
  kind: "goods",
  paymentTerms: "<value>",
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `version`                                                                        | *1*                                                                              | :heavy_minus_sign:                                                               | N/A                                                                              |
| `kind`                                                                           | [models.ApiOrderInvoiceRequestKind](../models/api-order-invoice-request-kind.md) | :heavy_check_mark:                                                               | N/A                                                                              |
| `incoterms`                                                                      | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `incotermsDetail`                                                                | *string*                                                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `permits`                                                                        | [models.Permit](../models/permit.md)[]                                           | :heavy_minus_sign:                                                               | N/A                                                                              |
| `paymentDate`                                                                    | [Date](../types/rfcdate.md)                                                      | :heavy_minus_sign:                                                               | N/A                                                                              |
| `paymentTerms`                                                                   | *string*                                                                         | :heavy_check_mark:                                                               | N/A                                                                              |
| `language`                                                                       | [models.Language](../models/language.md)                                         | :heavy_minus_sign:                                                               | N/A                                                                              |
| `paidInForeignCurrency`                                                          | *boolean*                                                                        | :heavy_minus_sign:                                                               | N/A                                                                              |
| `lineUnits`                                                                      | [models.LineUnit](../models/line-unit.md)[]                                      | :heavy_minus_sign:                                                               | N/A                                                                              |