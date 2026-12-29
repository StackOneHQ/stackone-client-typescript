# StackoneRpcActionSyncedActionsResponseResponseBody

The synced drive exceeds the maximum nested scan size (`nested_items_drive_too_large`) or a single record exceeds the page byte budget (`nested_items_record_too_large`; use its `next` cursor to resume past it).


## Supported Types

### `errors.ActionsSyncedDriveTooLargeError`

```typescript
const value: errors.ActionsSyncedDriveTooLargeError = {
  errorCode: "nested_items_drive_too_large",
  maxItems: 500000,
  message:
    "The synced copy of this drive holds more than 500000 items, which is more than a nested_items read can resolve. No items were returned.",
  statusCode: 413,
  timestamp: new Date("2023-05-30T00:00:00.000Z"),
};
```

### `errors.ActionsSyncedRecordTooLargeError`

```typescript
const value: errors.ActionsSyncedRecordTooLargeError = {
  errorCode: "nested_items_record_too_large",
  maxPageBytes: 5242880,
  message:
    "Record \"item-1\" exceeds the 5242880-byte page size limit and cannot be returned by a nested_items read.",
  next: "<value>",
  recordId: "<id>",
  statusCode: 413,
  timestamp: new Date("2023-05-30T00:00:00.000Z"),
};
```

