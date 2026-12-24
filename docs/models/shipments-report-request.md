# ShipmentsReportRequest

Envíos de salida de Mercado Libre y Tiendanube vinculados a ventas importadas, por fecha de creación del envío en Argentina. Los montos son en ARS. Requiere visibilidad de reportes de toda la empresa.

## Example Usage

```typescript
import { ShipmentsReportRequest } from "lapyme/models";

let value: ShipmentsReportRequest = {
  source: "shipments",
  period: {
    startDate: new Date("2026-01-01"),
    endDate: new Date("2026-03-31"),
  },
  measures: [
    "buyer_shipping_charge",
  ],
};
```

## Fields

| Field                                                                                                                               | Type                                                                                                                                | Required                                                                                                                            | Description                                                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `source`                                                                                                                            | *"shipments"*                                                                                                                       | :heavy_check_mark:                                                                                                                  | N/A                                                                                                                                 |
| `period`                                                                                                                            | [models.ReportPeriod](../models/report-period.md)                                                                                   | :heavy_check_mark:                                                                                                                  | N/A                                                                                                                                 |
| `dimensions`                                                                                                                        | [models.ShipmentsReportRequestDimension](../models/shipments-report-request-dimension.md)[]                                         | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |
| `measures`                                                                                                                          | [models.ShipmentsReportRequestMeasure](../models/shipments-report-request-measure.md)[]                                             | :heavy_check_mark:                                                                                                                  | N/A                                                                                                                                 |
| `dimensionFilters`                                                                                                                  | [models.ShipmentsReportRequestDimensionFilters](../models/shipments-report-request-dimension-filters.md)                            | :heavy_minus_sign:                                                                                                                  | Filtros por dimensión. Cada clave debe ser una dimensión filtrable para la fuente. El valor es un array de IDs o valores a incluir. |
| `filters`                                                                                                                           | Record<string, *any*>[]                                                                                                             | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |
| `resultFilters`                                                                                                                     | Record<string, *any*>[]                                                                                                             | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |
| `includeTotals`                                                                                                                     | *boolean*                                                                                                                           | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |
| `reportingCurrency`                                                                                                                 | *"ARS"*                                                                                                                             | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |