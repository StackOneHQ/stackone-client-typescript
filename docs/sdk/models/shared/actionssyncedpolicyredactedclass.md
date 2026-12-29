# ActionsSyncedPolicyRedactedClass

## Example Usage

```typescript
import { ActionsSyncedPolicyRedactedClass } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: ActionsSyncedPolicyRedactedClass = {
  class: "<value>",
};
```

## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `class`                               | *string*                              | :heavy_check_mark:                    | PII class redacted from the response. |
| `level`                               | *string*                              | :heavy_minus_sign:                    | Policy level that redacted the class. |