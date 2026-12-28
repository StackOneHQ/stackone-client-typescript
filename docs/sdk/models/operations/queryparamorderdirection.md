# QueryParamOrderDirection

Direction to order results. Support varies by connector (currently Google Drive only; unsupported connectors ignore this filter). When order_by is omitted on Google Drive, sorts folders by name (or viewedByMeTime for drive_id=recent).

## Example Usage

```typescript
import { QueryParamOrderDirection } from "@stackone/stackone-client-ts/sdk/models/operations";

let value: QueryParamOrderDirection = QueryParamOrderDirection.Asc;
```

## Values

| Name   | Value  |
| ------ | ------ |
| `Asc`  | asc    |
| `Desc` | desc   |