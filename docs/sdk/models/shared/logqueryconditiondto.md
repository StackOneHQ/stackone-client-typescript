# LogQueryConditionDto

## Example Usage

```typescript
import { LogQueryConditionDto, LogQueryConditionDtoField, Operator } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: LogQueryConditionDto = {
  field: LogQueryConditionDtoField.IsBackground,
  operator: Operator.Gt,
  values: [
    "<value 1>",
    "<value 2>",
  ],
};
```

## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `field`                                                                                     | [shared.LogQueryConditionDtoField](../../../sdk/models/shared/logqueryconditiondtofield.md) | :heavy_check_mark:                                                                          | The log field to compare                                                                    |
| `operator`                                                                                  | [shared.Operator](../../../sdk/models/shared/operator.md)                                   | :heavy_check_mark:                                                                          | eq matches any of the values and ne none of them; gt, gte, lt and lte compare one number    |
| `values`                                                                                    | *string*[]                                                                                  | :heavy_check_mark:                                                                          | Alternative values within the field; a comparison takes exactly one finite number           |