# ApiSharedObjectdcf7642113

## Example Usage

```typescript
import { ApiSharedObjectdcf7642113 } from "lapyme/models";

let value: ApiSharedObjectdcf7642113 = {
  object: "attachment_upload",
  attachmentId: "912c0423-d0c1-40e7-b82b-47c0987a3656",
  status: "ready",
  originalFilename: "<value>",
  mimeType: "image/jpeg",
  sizeBytes: 96063,
};
```

## Fields

| Field                                                                                                                  | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `object`                                                                                                               | *"attachment_upload"*                                                                                                  | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `attachmentId`                                                                                                         | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `status`                                                                                                               | [models.ApiSharedEnum7ea6f1bdde](../models/api-shared-enum7ea6f1bdde.md)                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `originalFilename`                                                                                                     | *string*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `mimeType`                                                                                                             | [models.ApiSharedEnumbf399e5c67](../models/api-shared-enumbf399e5c67.md)                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `sizeBytes`                                                                                                            | *number*                                                                                                               | :heavy_check_mark:                                                                                                     | N/A                                                                                                                    |
| `alreadyUploaded`                                                                                                      | *true*                                                                                                                 | :heavy_minus_sign:                                                                                                     | El objeto ya existe. Completá la reserva.                                                                              |
| `uploadUrl`                                                                                                            | *string*                                                                                                               | :heavy_minus_sign:                                                                                                     | URL firmada para cargar un solo archivo. Enviá sus bytes con PUT, sin formulario y con el tamaño exacto de size_bytes. |