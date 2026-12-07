# Ranking

How the results were ranked: `semantic` (by embedding), `lexical` (by keyword, while the search models are unavailable; always `truncated`) or `listing` (the `*` query, unranked).

## Example Usage

```typescript
import { Ranking } from "@stackone/stackone-client-ts/sdk/models/shared";

let value: Ranking = Ranking.Listing;
```

## Values

| Name       | Value      |
| ---------- | ---------- |
| `Semantic` | semantic   |
| `Lexical`  | lexical    |
| `Listing`  | listing    |