# QueryParamMineOnly

When "true", only include folders owned by the authenticated account. Support varies by connector (currently Google Drive only; unsupported connectors ignore this filter). On Google Drive, matches nothing in Shared Drives because Shared Drive items have no individual owners.

## Example Usage

```typescript
import { QueryParamMineOnly } from "@stackone/stackone-client-ts/sdk/models/operations";

let value: QueryParamMineOnly = QueryParamMineOnly.True;
```

## Values

| Name    | Value   |
| ------- | ------- |
| `True`  | true    |
| `False` | false   |