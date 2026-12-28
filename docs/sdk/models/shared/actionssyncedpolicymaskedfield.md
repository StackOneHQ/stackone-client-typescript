# ActionsSyncedPolicyMaskedField

## Example Usage

```typescript
import { ActionsSyncedPolicyMaskedField } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: ActionsSyncedPolicyMaskedField = {
  path: "/etc",
};
```

## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `level`                             | *string*                            | :heavy_minus_sign:                  | Policy level that masked the field. |
| `path`                              | *string*                            | :heavy_check_mark:                  | Field path masked by policy.        |