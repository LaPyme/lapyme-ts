# Authority

member: las lecturas de esta credencial aplican la visibilidad de este miembro (app conectada). organization: una API key de la organización lee con alcance de organización.

## Example Usage

```typescript
import { Authority } from "lapyme/models";

let value: Authority = "organization";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"member" | "organization" | Unrecognized<string>
```