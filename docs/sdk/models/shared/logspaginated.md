# LogsPaginated

## Example Usage

```typescript
import { LogsPaginated, LogType } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: LogsPaginated = {
  data: [
    {
      actionRunId: "adbf752f-6457-4ddd-89b3-98ae2252b83b",
      logId: "adbf752f-6457-4ddd-89b3-98ae2252b83b",
      logType: LogType.Action,
    },
  ],
  page: 1,
  pageSize: 25,
  total: 100,
};
```

## Fields

| Field                                      | Type                                       | Required                                   | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `data`                                     | *shared.LogsPaginatedData*[]               | :heavy_check_mark:                         | The list of logs (ActionLog or UnifiedLog) |                                            |
| `page`                                     | *number*                                   | :heavy_check_mark:                         | The page number returned                   | 1                                          |
| `pageSize`                                 | *number*                                   | :heavy_check_mark:                         | The number of results per page             | 25                                         |
| `total`                                    | *number*                                   | :heavy_check_mark:                         | Total number of logs matching the filters  | 100                                        |