# GetApiOrganizationResponse

## Example Usage

```typescript
import { GetApiOrganizationResponse } from "lapyme/models/operations";

let value: GetApiOrganizationResponse = {
  headers: {
    "key": [],
    "key1": [],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "organization",
      id: "298d17cd-b5cb-406a-ba5c-5f9fc4a1314f",
      name: "<value>",
      slug: "<value>",
      legalName: "<value>",
      logoUrl: "https://submissive-harp.net",
      taxId: "<id>",
      taxIdType: "<value>",
      taxCategory: "<value>",
      personType: "<value>",
      address: "22753 N 9th Street",
      apartment: null,
      city: "Allen",
      provinceId: "<id>",
      postalCode: "79412",
      country: "United States of America",
      phone: null,
      email: "Thad_Abbott72@hotmail.com",
      roundingPreference: "<value>",
      settings: {
        pricesIncludeTax: false,
        quantityDecimalPlaces: 778669,
      },
      defaultCurrency: "ARS",
      timezone: "UTC-3",
      createdAt: new Date("2025-03-07T21:53:20.933Z"),
      updatedAt: new Date("2025-03-21T21:44:01.571Z"),
      accountingCircuits: [
        {
          object: "accounting_circuit",
          id: "da841445-5d24-4794-b36d-f7081ba9f8dc",
          name: "<value>",
          voucherLetters: [
            "A",
          ],
          pointOfSaleIds: [
            "4fd4f030-97b2-4b44-a64f-77dae331789d",
            "001514ae-bed5-48c7-be10-c94867901215",
            "746bb88d-914e-48b7-a9d3-72d707e29f83",
          ],
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `headers`                                                                   | Record<string, *string*[]>                                                  | :heavy_check_mark:                                                          | N/A                                                                         |
| `result`                                                                    | [models.ApiOrganizationResponse](../../models/api-organization-response.md) | :heavy_check_mark:                                                          | N/A                                                                         |