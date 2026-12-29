# OrderDirection

Direction to order results. Support varies by connector (currently Google Drive only; unsupported connectors ignore this filter). When order_by is omitted on Google Drive, sorts files by modifiedTime (or viewedByMeTime for drive_id=recent); ignored when filter[content] is set.

## Example Usage

```typescript
import { OrderDirection } from "@stackone/stackone-client-ts/sdk/models/operations";

let value: OrderDirection = OrderDirection.Desc;
```

## Values

| Name   | Value  |
| ------ | ------ |
| `Asc`  | asc    |
| `Desc` | desc   |