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
  sources: [
    {
      customerId: "32829b8a-93d6-442c-a9d9-ec2927b680de",
      code: "<value>",
      name: "<value>",
      taxId: "<id>",
      mode: "duplicate",
      locationName: "<value>",
      documentCounts: {
        "key": 781238,
        "key1": 24989,
        "key2": 875619,
      },
      balance: {
        ars: 335843,
        usd: 919844,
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
          differences: [],
        },
      ],
    },
  ],
  locations: [],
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

