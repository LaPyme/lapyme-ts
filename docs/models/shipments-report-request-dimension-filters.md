# ShipmentsReportRequestDimensionFilters

Filtros por dimensión. Cada clave debe ser una dimensión filtrable para la fuente. El valor es un array de IDs o valores a incluir.

## Example Usage

```typescript
import { ShipmentsReportRequestDimensionFilters } from "lapyme/models";

let value: ShipmentsReportRequestDimensionFilters = {};
```

## Fields

| Field                   | Type                    | Required                | Description             |
| ----------------------- | ----------------------- | ----------------------- | ----------------------- |
| `shippingChannel`       | *string*[]              | :heavy_minus_sign:      | N/A                     |
| `shippingMethod`        | *string*[]              | :heavy_minus_sign:      | N/A                     |
| `destinationProvince`   | *string*[]              | :heavy_minus_sign:      | N/A                     |
| `destinationLocality`   | *string*[]              | :heavy_minus_sign:      | N/A                     |
| `destinationPostalCode` | *string*[]              | :heavy_minus_sign:      | N/A                     |