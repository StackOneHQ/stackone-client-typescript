# ActionsSyncedCursorExpiredError

## Example Usage

```typescript
import { ActionsSyncedCursorExpiredError } from "@stackone/stackone-client-ts/sdk/models/errors";

// No examples available for this model
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     | Example                                                                                         |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `errorCode`                                                                                     | *string*                                                                                        | :heavy_check_mark:                                                                              | Machine-readable error code (`nested_items_cursor_expired`).                                    | nested_items_cursor_expired                                                                     |
| `message`                                                                                       | *string*                                                                                        | :heavy_check_mark:                                                                              | Error message                                                                                   | This cursor belongs to an earlier full sync of the drive. Restart the listing without a cursor. |
| `statusCode`                                                                                    | *number*                                                                                        | :heavy_check_mark:                                                                              | HTTP status code                                                                                | 410                                                                                             |
| `timestamp`                                                                                     | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)   | :heavy_check_mark:                                                                              | Timestamp when the error occurred                                                               | 2023-05-30T00:00:00.000Z                                                                        |