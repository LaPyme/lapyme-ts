# UploadApiCustomerPaymentAttachmentResponse

## Example Usage

```typescript
import { UploadApiCustomerPaymentAttachmentResponse } from "lapyme/models/operations";

let value: UploadApiCustomerPaymentAttachmentResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    requestId: "<id>",
    data: {
      object: "attachment_upload",
      attachmentId: "0695c521-f54f-4ab9-8ebf-66a24df5e89d",
      status: "pending",
      originalFilename: "<value>",
      mimeType: "image/jpeg",
      sizeBytes: 379886,
    },
  },
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `headers`                                                                       | Record<string, *string*[]>                                                      | :heavy_check_mark:                                                              | N/A                                                                             |
| `result`                                                                        | [models.ApiSharedObject6c2896af8c](../../models/api-shared-object6c2896af8c.md) | :heavy_check_mark:                                                              | N/A                                                                             |