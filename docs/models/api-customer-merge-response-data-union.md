# ApiCustomerMergeResponseDataUnion


## Supported Types

### `models.DataCustomerMergePreview`

```typescript
const value: models.DataCustomerMergePreview = {
  object: "customer_merge_preview",
  targetCustomerId: "6441ceb8-9c65-4123-a06e-168ebc2162b8",
  targetName: "<value>",
  targetLocationName: "<value>",
  balanceBefore: {
    ars: 623984,
    usd: 28248,
  },
  balanceAfter: {
    ars: 173554,
    usd: 473851,
  },
  becomesSupplier: true,
  adoptedSupplierLeadTimeDays: 365414,
  sources: [
    {
      customerId: "6631ae5e-695b-4b24-ab56-b7c7f04231cf",
      code: "<value>",
      name: "<value>",
      taxId: "<id>",
      mode: "location",
      locationName: "<value>",
      documentCounts: {
        "key": 742914,
        "key1": 962232,
      },
      balance: {
        ars: 882688,
        usd: 951317,
      },
      differences: [
        {
          field: "<value>",
          targetValue: "<value>",
          sourceValue: "<value>",
        },
      ],
      existingLocations: [
        {
          name: "<value>",
          joinsExisting: false,
          differences: [
            {
              field: "<value>",
              targetValue: "<value>",
              sourceValue: "<value>",
            },
          ],
        },
      ],
    },
  ],
  locations: [
    {
      name: "<value>",
      status: "existing",
      isActive: false,
    },
  ],
};
```

### `models.DataCustomerMerge`

```typescript
const value: models.DataCustomerMerge = {
  object: "customer_merge",
  id: "038bca00-fcb4-4a29-a665-4551d668c6fe",
  targetCustomerId: "c2d391ac-eaaa-4304-8954-d438d6e91d13",
  mergedAt: new Date("2025-12-14T16:52:32.161Z"),
  replayed: false,
  sources: [],
};
```

