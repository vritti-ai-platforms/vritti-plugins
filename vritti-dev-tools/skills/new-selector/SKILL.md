---
name: new-selector
description: Creates a full-stack selector — backend select-api endpoint + app-local typed Selector and Filter components. Use when adding a new dropdown/select for a domain entity.
---

# New Selector — Full Stack

You are creating a new selector for the entity described in "$ARGUMENTS". This involves both backend (select-api endpoint) and frontend (app-local Selector + Filter components under `src/selectors/<entity>/`, typed by the endpoint's additionals). Follow every step exactly.

---

## Step 0: Gather Information

Before writing any code, determine:

1. **Entity name** (PascalCase): e.g., `Zone`, `Warehouse`, `Supplier`
2. **Plural name** (kebab-case): e.g., `zones`, `warehouses`, `suppliers`
3. **Which server** has the domain module: `cloud-server` or `core-server`
4. **DB table name** and which columns to expose: typically `id` (value) + `name` (label), optionally `code` (description)
5. **Filter field name** (camelCase): typically `{entity}Id` (e.g., `zoneId`, `warehouseId`)
6. **Additionals** the pickers read off a picked option (e.g. a supplier's `currencyCode`), with their real types
7. **Inputs** that narrow the list (e.g. `inventoryItemId`, `activeOnly`) and, if callers need different additionals, the **modes** (e.g. `plain` / `priced`)
8. **Which app** consumes it (`commerce-mf`, `core-web`, `cloud-web`, …) — selectors are app-local

If any of these are unclear from the user's request, **ask before proceeding**.

---

## Step 1: Backend — Repository allow-lists + Domain Service Method

Every field a caller can shape is an **allow-list the select declares** (`.claude/rules/select-queries.md`): value,
label, description, groupId, additionals and sort. A key outside a list is a 400. Declare exactly the keys this
selector's callers will send (Step 3's `fieldKeys`), with the columns from the schema.

**File**: `modules/domain/{entity}/repositories/{entity}.repository.ts`

```typescript
// Returns {entity} options for the select component
findForSelectOptions(query: SelectOptionsQueryDto): Promise<SelectQueryResult> {
  return this.findForSelect({
    ...selectPageOptions(query), // paging + search + the caller's keys (`requested`)
    value: { default: 'id', allowed: { id: {entities}.id } },
    label: { default: 'name', allowed: { name: {entities}.name } },
    description: { default: 'code', allowed: { code: {entities}.code } }, // omit when there is none
    searchKeys: ['name', 'code'],
    orderBy: { default: 'name', allowed: { name: {entities}.name, code: {entities}.code } },
  });
}
```

Extra fields go in `additionals: { allowed }` (a value read through a join names its `{ table, on }` — added as a left
join only when requested); a grouping goes in `groupId` with its `groups`; the order in `orderBy: { default, allowed }`
(required — master data by name, documents newest first, stock by first expiry). Never `query.valueKey || 'id'` or a
pass-through `query.additionalKeys`.

**File**: `modules/domain/{entity}/services/{entity}.service.ts`

```typescript
// Returns paginated {entity} options for the select component
findForSelect(query: SelectOptionsQueryDto): Promise<SelectQueryResult> {
  this.logger.log(`Fetched {entity} select options (limit: ${query.limit}, offset: ${query.offset})`);
  return this.{entity}Repository.findForSelectOptions(query);
}
```

Import `SelectOptionsQueryDto`, `SelectQueryResult` and `selectPageOptions` from `@vritti/api-sdk/select`.

---

## Step 2: Backend — Select-API Controller

Create a new controller in the select-api module.

**File**: `modules/select-api/controllers/{entity}-select.controller.ts`

```typescript
import { Controller, Get, Logger, Query } from '@nestjs/common';
import { ApiBearerAuth, ApiTags } from '@nestjs/swagger';
import { RequireSession, SelectOptionsQueryDto, type SelectQueryResult } from '@vritti/api-sdk';
import { SessionTypeValues } from '@/db/schema';
import { {Entity}Service } from '@domain/{entity}/services/{entity}.service';

@ApiTags('Select')
@ApiBearerAuth()
@RequireSession(SessionTypeValues.CLOUD, SessionTypeValues.ADMIN)
@Controller('{entities}')
export class {Entity}SelectController {
  private readonly logger = new Logger({Entity}SelectController.name);

  constructor(private readonly {entity}Service: {Entity}Service) {}

  // Returns paginated {entity} options for the select component
  @Get()
  findForSelect(@Query() query: SelectOptionsQueryDto): Promise<SelectQueryResult> {
    this.logger.log('GET /select-api/{entities}');
    return this.{entity}Service.findForSelect(query);
  }
}
```

**Register** the controller in `modules/select-api/select.module.ts`:
- Add the domain module to `imports` (if not already imported)
- Add the controller to `controllers`

---

## Step 3: Frontend — Source union and field map

Selectors live in the consuming app: `src/selectors/{entity}/`, imported as `@/selectors/{entity}`. Read
`.claude/rules/select-filter-conventions.md` first.

**File**: `src/schemas/{entity}.ts` — mirror the server's allow-lists from Step 1:
```typescript
export type {Entity}SelectSource = 'id' | 'name' | 'code';

export interface {Entity}SelectFields {
  currencyCode: CurrencyCode;
  parentId: string | null;
}
```

`{Entity}SelectSource` = the keys allowed for value / label / description; `{Entity}SelectFields` = the allow-listed
additionals with real types (`| null` only for nullable columns). A select with modes gets one field map per mode and
`export const {Entity}PickerModeValues = { … } as const` matching the server's mode names.

---

## Step 4: Frontend — Selector Component

**File**: `src/selectors/{entity}/{Entity}Selector.tsx`
```typescript
import {
  Select,
  type SelectedOption,
  type SelectorDefaults,
  type SelectorKeys,
  type SelectorProps,
  selectorProps,
} from '@vritti/quantum-ui/Select';
import type { {Entity}SelectFields, {Entity}SelectSource } from '@/schemas/{entity}';

const ADDITIONAL_KEYS = 'currencyCode,parentId' as const;

const DEFAULTS: SelectorDefaults<{Entity}SelectFields, typeof ADDITIONAL_KEYS, {Entity}SelectSource, {Entity}SelectSort> = {
  fieldKeys: { valueKey: 'id', labelKey: 'name', descriptionKey: 'code', additionalKeys: ADDITIONAL_KEYS },
};

export type {Entity}Option = SelectedOption<{Entity}SelectFields, typeof ADDITIONAL_KEYS>;

export type {Entity}SelectorProps<TKeys extends string = never, TClearable extends boolean = false> = SelectorProps<
  {Entity}SelectFields,
  TKeys,
  {Entity}SelectSource,
  typeof ADDITIONAL_KEYS,
  TClearable,
  {Entity}SelectSort
> & { parentId?: string };

// Pre-configured Select for {entity} selection with async search
export function {Entity}Selector<TKeys extends string = never, TClearable extends boolean = false>({
  parentId,
  fieldKeys,
  ...props
}: {Entity}SelectorProps<TKeys, TClearable>) {
  return (
    <Select<{Entity}SelectFields, SelectorKeys<TKeys, typeof ADDITIONAL_KEYS>, {Entity}SelectSource, TClearable, {Entity}SelectSort>
      label="{Display Label}"
      placeholder="Select {display label}"
      searchable
      {...selectorProps(DEFAULTS, fieldKeys)}
      {...props}
      optionsEndpoint="{prefix}select-api/{entities}"
      params={parentId ? { parentId } : {}}
    />
  );
}
```

- No default additionals → `NoAdditionalKeys` instead of `typeof ADDITIONAL_KEYS`; drop the const.
- `{Entity}SelectSort` (in the schema, beside `{Entity}SelectSource`) lists the server select's `orderBy.allowed` keys.
- `TClearable` is the usage's `clearable`, inferred (`false` / left out → the handler gets the option; `true` or computed →
  option or `null`). A selector is never clearable by default: the usage that may clear
  passes `clearable`.
- Default rendering (`transformDescription`, `renderOption`, …) goes in `DEFAULTS.rendering`.
- With modes: props are a union on `mode`, one `SelectorDefaults` per mode, and `params` carries `mode` (see the rule).
- A usage may pass `fieldKeys` (each key replaces the default) and rendering props; one that passes `fieldKeys` must
  pass `renderOption` too (`SingleSelectRow` / `MultiSelectRow` for the plain look). A binding that needs a fixed
  component passes `{Entity}Selector<never>`.

---

## Step 5: Frontend — Filter Component

**File**: `src/selectors/{entity}/{Entity}Filter.tsx`
```typescript
import {
  type NoAdditionalKeys,
  SelectFilter,
  type SelectorDefaults,
  type SelectorFilterProps,
  type SelectorKeys,
  selectorFilterProps,
} from '@vritti/quantum-ui/Select';
import type { {Entity}SelectFields, {Entity}SelectSource } from '@/schemas/{entity}';

const DEFAULTS: SelectorDefaults<{Entity}SelectFields, NoAdditionalKeys, {Entity}SelectSource, {Entity}SelectSort> = {
  fieldKeys: { valueKey: 'id', labelKey: 'name' },
};

export type {Entity}FilterProps<TKeys extends string = never, TClearable extends boolean = true> = SelectorFilterProps<
  {Entity}SelectFields,
  TKeys,
  {Entity}SelectSource,
  NoAdditionalKeys,
  TClearable,
  {Entity}SelectSort
>;

// Pre-configured SelectFilter for {entity} filtering with async search
export function {Entity}Filter<TKeys extends string = never, TClearable extends boolean = true>({
  fieldKeys,
  ...props
}: {Entity}FilterProps<TKeys, TClearable>) {
  return (
    <SelectFilter<{Entity}SelectFields, SelectorKeys<TKeys, NoAdditionalKeys>, {Entity}SelectSource, TClearable, {Entity}SelectSort>
      name="{entityId}"
      label="{Display Label}"
      placeholder="Select {display label}"
      {...selectorFilterProps(DEFAULTS, fieldKeys)}
      {...props}
      optionsEndpoint="{prefix}select-api/{entities}"
    />
  );
}
{Entity}Filter.displayName = '{Entity}Filter';
{Entity}Filter.defaultLabel = '{Display Label}';
{Entity}Filter.defaultName = '{entityId}';
```

---

## Step 6: Build and Verify

1. **Type-check the server**: `cd {server}/apps/{app} && npx tsc --noEmit`
2. **Type-check the app**: `npx tsc --noEmit -p apps/<app>/tsconfig.json` — zero errors
3. **Prove the typing**: temporarily misspell a key (`'currencyCod'`) and read an unasked field off the option — both
   must fail to compile; then revert
4. `pnpm biome check --write` on the touched files

---

## Conventions Checklist

- [ ] `//` comments only (no JSDoc)
- [ ] Every method has a one-liner `//` comment
- [ ] Selector lives in the app's `src/selectors/{entity}/`, never in quantum-ui
- [ ] Server: every field an allow-list (`select-queries.md`); modes = a DTO per mode + `@SelectModeQuery` / `@SelectModePayload`
- [ ] Source union + field map in `src/schemas/{entity}.ts` mirror the server; keys `as const`; `{Entity}Option` exported
- [ ] `SelectorDefaults` hold default keys + rendering; `{...selectorProps(DEFAULTS, fieldKeys)}` → `{...props}` → `optionsEndpoint` / `params`
- [ ] Named inputs; `params` owned by the selector (and carries `mode` on a moded endpoint)
- [ ] No guards on `additionals` reads at call sites
- [ ] Generic `export function` components, no `forwardRef`; filters assign `displayName` / `defaultLabel` / `defaultName`
- [ ] No comments on types, type members, constants or between props
- [ ] Controller is thin: log + one service call
- [ ] Exceptions from `@vritti/api-sdk`, not `@nestjs/common`

---

## Reference: Existing Selectors

| Entity | Endpoint | fieldKeys | Filter name |
|--------|----------|-----------|-------------|
| App | `select-api/apps` | id, name, code | `appId` |
| AppCode | `select-api/app-codes` | code, name, code | `appCode` |
| CloudProvider | `select-api/cloud-providers` | id, name | `cloudProviderId` |
| Deployment | `select-api/deployments` | id, name | `deploymentId` |
| Feature | `select-api/features` | id, name, code | `featureId` |
| Industry | `select-api/industries` | id, name | `industryId` |
| Plan | `select-api/plans` | id, name | `planId` |
| Region | `select-api/regions` | id, name | `regionId` |

Static selectors (no backend): Currency, Locale, Timezone — use `options` prop instead of `optionsEndpoint`.

---

Now implement the selector for the entity the user described. Read the existing domain service and DB schema first, then build in order: service method → controller → field map → selector → filter → typecheck.
