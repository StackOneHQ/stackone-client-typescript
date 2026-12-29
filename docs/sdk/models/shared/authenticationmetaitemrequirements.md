# AuthenticationMetaItemRequirements

Provider access, such as an admin role or permission, needed to set up or link with this method

## Example Usage

```typescript
import { AuthenticationMetaItemRequirements } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: AuthenticationMetaItemRequirements = {};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `config`                                                                                          | *string*                                                                                          | :heavy_minus_sign:                                                                                | Provider access needed by the end-user to link an account, in Markdown                            |
| `setup`                                                                                           | *string*                                                                                          | :heavy_minus_sign:                                                                                | Provider access needed to set up the connector profile (e.g., creating an OAuth app), in Markdown |