# Groups

## Example Usage

```typescript
import { Groups } from "lapyme/models/operations";

let value: Groups = {
  overdue: {
    key: "<key>",
    rows: {
      payables: {
        inflows: 125873,
        outflows: 313187,
        net: 482910,
        itemCount: 585559,
        unvaluedCheckCount: 85739,
      },
      receivables: {
        inflows: 785587,
        outflows: 434960,
        net: 794638,
        itemCount: 211725,
        unvaluedCheckCount: 656451,
      },
      issuedChecks: {
        inflows: 335727,
        outflows: 76509,
        net: 257111,
        itemCount: 218499,
        unvaluedCheckCount: 263181,
      },
      receivedChecks: {
        inflows: 892573,
        outflows: 732192,
        net: 772985,
        itemCount: 182191,
        unvaluedCheckCount: 126872,
      },
    },
    totals: {
      inflows: 685408,
      outflows: 347246,
      net: 545835,
      itemCount: 825134,
      unvaluedCheckCount: 346016,
    },
  },
  undated: {
    key: "<key>",
    rows: {
      payables: {
        inflows: 125873,
        outflows: 313187,
        net: 482910,
        itemCount: 585559,
        unvaluedCheckCount: 85739,
      },
      receivables: {
        inflows: 785587,
        outflows: 434960,
        net: 794638,
        itemCount: 211725,
        unvaluedCheckCount: 656451,
      },
      issuedChecks: {
        inflows: 335727,
        outflows: 76509,
        net: 257111,
        itemCount: 218499,
        unvaluedCheckCount: 263181,
      },
      receivedChecks: {
        inflows: 892573,
        outflows: 732192,
        net: 772985,
        itemCount: 182191,
        unvaluedCheckCount: 126872,
      },
    },
    totals: {
      inflows: 685408,
      outflows: 347246,
      net: 545835,
      itemCount: 825134,
      unvaluedCheckCount: 346016,
    },
  },
  afterPeriod: {
    key: "<key>",
    rows: {
      payables: {
        inflows: 125873,
        outflows: 313187,
        net: 482910,
        itemCount: 585559,
        unvaluedCheckCount: 85739,
      },
      receivables: {
        inflows: 785587,
        outflows: 434960,
        net: 794638,
        itemCount: 211725,
        unvaluedCheckCount: 656451,
      },
      issuedChecks: {
        inflows: 335727,
        outflows: 76509,
        net: 257111,
        itemCount: 218499,
        unvaluedCheckCount: 263181,
      },
      receivedChecks: {
        inflows: 892573,
        outflows: 732192,
        net: 772985,
        itemCount: 182191,
        unvaluedCheckCount: 126872,
      },
    },
    totals: {
      inflows: 685408,
      outflows: 347246,
      net: 545835,
      itemCount: 825134,
      unvaluedCheckCount: 346016,
    },
  },
  creditsAndAdvances: {
    key: "<key>",
    rows: {
      payables: {
        inflows: 125873,
        outflows: 313187,
        net: 482910,
        itemCount: 585559,
        unvaluedCheckCount: 85739,
      },
      receivables: {
        inflows: 785587,
        outflows: 434960,
        net: 794638,
        itemCount: 211725,
        unvaluedCheckCount: 656451,
      },
      issuedChecks: {
        inflows: 335727,
        outflows: 76509,
        net: 257111,
        itemCount: 218499,
        unvaluedCheckCount: 263181,
      },
      receivedChecks: {
        inflows: 892573,
        outflows: 732192,
        net: 772985,
        itemCount: 182191,
        unvaluedCheckCount: 126872,
      },
    },
    totals: {
      inflows: 685408,
      outflows: 347246,
      net: 545835,
      itemCount: 825134,
      unvaluedCheckCount: 346016,
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `overdue`                                                                       | [models.ApiSharedObject4a9b5e1e3d](../../models/api-shared-object4a9b5e1e3d.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `undated`                                                                       | [models.ApiSharedObject4a9b5e1e3d](../../models/api-shared-object4a9b5e1e3d.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `afterPeriod`                                                                   | [models.ApiSharedObject4a9b5e1e3d](../../models/api-shared-object4a9b5e1e3d.md) | :heavy_check_mark:                                                              | N/A                                                                             |
| `creditsAndAdvances`                                                            | [models.ApiSharedObject4a9b5e1e3d](../../models/api-shared-object4a9b5e1e3d.md) | :heavy_check_mark:                                                              | N/A                                                                             |