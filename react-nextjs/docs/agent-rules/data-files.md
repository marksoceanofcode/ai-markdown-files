# Data Files Rules

Follow these rules strictly whenever creating or modifying static data files under `data/**`.

Also follow [typescript-types.md](./typescript-types.md) and [naming-conventions.md](./naming-conventions.md).

---

## 1. Preferred Format & Single Export

- **Prefer `.ts` files** inside `data/` over `.json` so datasets are strictly type-checked at compile time. Use `.json` only when plain JSON is specifically required.
- Each `.ts` file in `data/` **SHOULD** export a single primary named item (e.g., `export const ExampleData: ... = [...]`).

---

## 2. Typing Data (`types/data/`)

- Every `.ts` data file **MUST** be explicitly typed using a `type` defined under `types/data/` (following [typescript-types.md](./typescript-types.md) — `type` over `interface`, default export for a single type or named exports for multiple types, re-exported through `types/data/index.ts` and `types/index.ts` so it is imported via `import { ... } from "@types"`).
- **Avoid identifier collisions**: If the exported data constant and its type share the same name (e.g., `ExampleData`), alias the imported type (e.g., `import type { ExampleData as ExampleDataType } from "@types";`) or use a distinct item type name (e.g., `DepartmentEntry`) to prevent TypeScript `TS2440` import/local declaration conflicts.

---

## 3. Alphabetical Key Ordering (A to Z)

- All object keys inside `data/` files **MUST** be organized in **alphabetical order (A to Z)** — including nested objects.
- Keep property keys in the corresponding `types/data/` type definition in alphabetical order (A to Z) as well for consistent readability.

---

## 4. Example

### Type Definition (`types/data/exampleData.ts`)

```ts
// types/data/exampleData.ts
type ExampleData = {
  department: string;
  name: string;
};

export default ExampleData;
```

```ts
// types/data/index.ts
export type { default as ExampleData } from "./exampleData";
```

```ts
// types/index.ts
export * from "./data";
```

### Data File (`data/exampleData.ts`)

```ts
// data/exampleData.ts
import type { ExampleData as ExampleDataType } from "@types";

export const ExampleData: ExampleDataType[] = [
  {
    department: "Engineering",
    name: "Jane Doe",
  },
  {
    department: "Design",
    name: "John Smith",
  },
];
```

*(Alternatively, naming the type `ExampleDataItem` allows `import type { ExampleDataItem } from "@types";` without needing an alias.)*

---

## Verification Checklist

Before finishing any task involving `data/**`, verify:

- [ ] `.ts` format is used instead of `.json` unless plain JSON is specifically required.
- [ ] Each `.ts` data file exports a single primary typed item.
- [ ] The backing type lives in `types/data/` and is re-exported via `types/index.ts` (`@types`).
- [ ] All object keys (including nested objects and type properties) are ordered alphabetically from A to Z.

