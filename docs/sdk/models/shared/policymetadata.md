# PolicyMetadata

Present when a runtime policy acted on the response or narrowed a free-text search.

## Example Usage

```typescript
import { ActionsSyncedResponseResult, PolicyMetadata } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: PolicyMetadata = {
  maskedFields: [],
  result: ActionsSyncedResponseResult.Allowed,
};
```

## Fields

| Field                                                                                                                                            | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `maskedFields`                                                                                                                                   | [shared.ActionsSyncedPolicyMaskedField](../../../sdk/models/shared/actionssyncedpolicymaskedfield.md)[]                                          | :heavy_check_mark:                                                                                                                               | Fields masked by policy rules.                                                                                                                   |
| `redactedClasses`                                                                                                                                | [shared.ActionsSyncedPolicyRedactedClass](../../../sdk/models/shared/actionssyncedpolicyredactedclass.md)[]                                      | :heavy_minus_sign:                                                                                                                               | PII classes redacted by `readPii` policy rules.                                                                                                  |
| `redactedUnclassified`                                                                                                                           | *boolean*                                                                                                                                        | :heavy_minus_sign:                                                                                                                               | Set to `true` when values were redacted without a named PII class.                                                                               |
| `result`                                                                                                                                         | [shared.ActionsSyncedResponseResult](../../../sdk/models/shared/actionssyncedresponseresult.md)                                                  | :heavy_check_mark:                                                                                                                               | Outcome of runtime policy evaluation on this response.                                                                                           |
| `search`                                                                                                                                         | [shared.Search](../../../sdk/models/shared/search.md)                                                                                            | :heavy_minus_sign:                                                                                                                               | How a policy narrowed a free-text search of a synced copy (`none` when no field remained searchable, `narrowed` when some fields were excluded). |