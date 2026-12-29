# MineOnly

When "true", only include files owned by the authenticated account. Support varies by connector (currently Google Drive only; unsupported connectors ignore this filter). On Google Drive, matches nothing in Shared Drives because Shared Drive items have no individual owners.

## Example Usage

```typescript
import { MineOnly } from "@stackone/stackone-client-ts/sdk/models/operations";

let value: MineOnly = MineOnly.True;
```

## Values

| Name    | Value   |
| ------- | ------- |
| `True`  | true    |
| `False` | false   |