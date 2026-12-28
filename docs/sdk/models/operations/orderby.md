# OrderBy

Field to order results by. Support varies by connector (currently Google Drive only; unsupported connectors ignore this filter). On Google Drive, defaults to asc for name and desc for updated_at, created_at, and size; ignored when filter[content] is set; large nested listings may be sorted only within each chunk.

## Example Usage

```typescript
import { OrderBy } from "@stackone/stackone-client-ts/sdk/models/operations";

let value: OrderBy = OrderBy.UpdatedAt;
```

## Values

| Name        | Value       |
| ----------- | ----------- |
| `Name`      | name        |
| `UpdatedAt` | updated_at  |
| `Size`      | size        |
| `CreatedAt` | created_at  |