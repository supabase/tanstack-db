# @supabase-labs/tanstack-db

> [!WARNING]
> **This package is deprecated and will get no further updates.** Use [`@tanstack/supabase-db-collection`](https://www.npmjs.com/package/@tanstack/supabase-db-collection) instead. Read the [Supabase collection docs](https://tanstack.com/db/latest/docs/collections/supabase-collection).

## Migration guide

### 1. Swap the packages

```bash
npm uninstall @supabase-labs/tanstack-db
npm install @tanstack/supabase-db-collection @tanstack/react-db @tanstack/query-core @supabase/supabase-js
```

`@tanstack/query-core` and `@supabase/supabase-js` are now peer dependencies.

The new package pins a specific `@tanstack/db` release candidate (`1.0.0-rc.1.10` as of `@tanstack/supabase-db-collection@1.0.0-rc.1.3`). Upgrade `@tanstack/react-db` (or the package for your framework) to a matching version.

### 2. Update imports

`supabaseCollectionOptions` keeps its name and its existing options: `tableName`, `schema`, `keys`, `supabase`, `realtime`, `realtimeUseFilter`, `queryClient`, and `defaultStringCollation`.

```diff
-import { supabaseCollectionOptions } from "@supabase-labs/tanstack-db";
+import { supabaseCollectionOptions } from "@tanstack/supabase-db-collection";
```

### 3. Rename `queryOnce`

`queryOnce` is now `experimental_queryOnce`, with the same `(callback, supabase)` signature.

```diff
-import { queryOnce } from "@supabase-labs/tanstack-db";
+import { experimental_queryOnce } from "@tanstack/supabase-db-collection";
```

Server-side aggregation now covers only `count`, `sum`, and `avg` of plain columns. `min` and `max` run client-side, so the matching rows are fetched.

### 4. Update composite keys

Composite keys used to be joined with `-`. They are now a JSON array string. Update any keys you build by hand and pass to `get`, `update`, or `delete`. Single-column keys are unchanged.

```diff
-collection.get("a-b");
+collection.get('["a","b"]');
```

### 5. Update `useLiveQuery` (React)

In the TanStack DB 1.0 release candidate, `useLiveQuery` takes `{ query }` and no dependency array.

```diff
-const { data } = useLiveQuery((q) => q.from({ todo: todos }), []);
+const { data } = useLiveQuery({ query: (q) => q.from({ todo: todos }) });
```

See the 1.0 RC migration notes in the [TanStack DB docs](https://tanstack.com/db/latest) for other changes.

### New options

- `syncMode`: `'on-demand'` (the default, which matches the behavior of this package) or `'eager'`.
- `parse`
- `serialize`

## Documentation for 0.1.0

The API docs for version 0.1.0 of this package remain available in the git history of this README.
