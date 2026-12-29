# ApiProductBulkAdjustmentResponseStatus

in_progress: the run has pending work. Counts cover the products adjusted so far. The rest continues in the background unless retry_required is true.

## Example Usage

```typescript
import { ApiProductBulkAdjustmentResponseStatus } from "lapyme/models";

let value: ApiProductBulkAdjustmentResponseStatus = "in_progress";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"completed" | "in_progress" | Unrecognized<string>
```