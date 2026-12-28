# Search

How a policy narrowed a free-text search of a synced copy (`none` when no field remained searchable, `narrowed` when some fields were excluded).

## Example Usage

```typescript
import { Search } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: Search = Search.None;

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

| Name                   | Value                  |
| ---------------------- | ---------------------- |
| `None`                 | none                   |
| `Narrowed`             | narrowed               |
| `UnmappedValue`        | unmapped_value         |
| -                      | `Unrecognized<string>` |