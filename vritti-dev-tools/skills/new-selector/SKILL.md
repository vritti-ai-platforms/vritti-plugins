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

## Step 1: Backend — Domain Service Method

Add `findForSelect` to the entity's existing domain service.

**File**: `modules/domain/{entity}/services/{entity}.service.ts`

```typescript
// Returns paginated {entity} options for the select component
findForSelect(query: SelectOptionsQueryDto): Promise<SelectQueryResult> {
  this.logger.log(`Fetched {entity} select options (limit: ${query.limit}, offset: ${query.offset})`);
  return this.{entity}Repository.findForSelect({
    value: query.valueKey || 'id',
    label: query.labelKey || 'name',
    description: query.descriptionKey,
    groupId: query.groupIdKey,
    search: query.search,
    limit: query.limit,
    offset: query.offset,
    values: query.values,
    excludeIds: query.excludeIds,
    orderBy: { name: 'asc' },
  });
}
```

Import `SelectOptionsQueryDto` and `SelectQueryResult` from `@vritti/api-sdk`. The `findForSelect` method is inherited from `PrimaryBaseRepository` — no repository changes needed.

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

## Step 3: Frontend — Field map

Selectors live in the consuming app: `src/selectors/{entity}/`, imported as `@/selectors/{entity}`. quantum-ui keeps
only the base `Select` / `SelectFilter` (and static-data selectors) — never add an entity selector there. Read
`.claude/rules/select-filter-conventions.md` first.

If the pickers read additionals, declare what the endpoint returns once, next to the entity's schemas:

**File**: `src/schemas/{entity}.ts`
```typescript
// What {prefix}select-api/{entities} returns as additionals
export interface {Entity}SelectFields {
  code: string;
  currencyCode: CurrencyCode;
  parentId: string | null;
}
```

Required fields with real types (`CurrencyCode`, enum types); `| null` only for nullable columns. If the selector has
modes, add the mode values here too:

```typescript
export const {Entity}PickerModeValues = { PLAIN: 'plain', PRICED: 'priced' } as const;
```

---

## Step 4: Frontend — Selector Component

**File**: `src/selectors/{entity}/{Entity}Selector.tsx`
```typescript
import { Select, type SelectedOption, type SelectProps } from '@vritti/quantum-ui/Select';
import type { DistributiveOmit } from '@vritti/quantum-ui/types/utility';
import { forwardRef } from 'react';
import type { {Entity}SelectFields } from '@/schemas/{entity}';

const ADDITIONAL_KEYS = 'code,currencyCode' as const;

// A {entity} picker's option: its code and currency
export type {Entity}Option = SelectedOption<{Entity}SelectFields, typeof ADDITIONAL_KEYS>;

export type {Entity}SelectorProps = DistributiveOmit<
  SelectProps<{Entity}SelectFields, typeof ADDITIONAL_KEYS>,
  'optionsEndpoint' | 'fieldKeys' | 'options' | 'params'
> & {
  // Lists only the {entities} under this parent
  parentId?: string;
};

// Pre-configured Select for {entity} selection with async search
export const {Entity}Selector = forwardRef<HTMLButtonElement, {Entity}SelectorProps>(({ parentId, ...props }, ref) => (
  <Select<{Entity}SelectFields, typeof ADDITIONAL_KEYS>
    ref={ref}
    label="{Display Label}"
    placeholder="Select {display label}"
    searchable
    optionsEndpoint="{prefix}select-api/{entities}"
    {...props}
    params={parentId ? { parentId } : {}}
    fieldKeys={{ valueKey: 'id', labelKey: 'name', descriptionKey: 'code', additionalKeys: ADDITIONAL_KEYS }}
  />
));
{Entity}Selector.displayName = '{Entity}Selector';
```

- **Keys are a literal** (`as const`) — a built string widens to `string` and fails to compile; a key not in the field
  map fails to compile. Compose with template types: `` `${ADDITIONAL_KEYS},${EXTRA_KEYS}` as const ``.
- **Named inputs, never `params`** — the selector omits `params` and maps its inputs to the server's query params
  itself, sending each only when it applies.
- `optionsEndpoint` / `fieldKeys` / `params` go **after** `{...props}` (owned); defaults before it.
- No additionals → no generics and no `ADDITIONAL_KEYS`; `fieldKeys={{ valueKey: 'id', labelKey: 'name' }}`.

**Modes** — when callers need different additionals, the props are a union on a fixed-literal `mode`, and each mode
fixes its keys and its required inputs:

```typescript
export type {Entity}SelectorProps =
  | ({Entity}PickerProps<typeof ADDITIONAL_KEYS> & { mode?: typeof {Entity}PickerModeValues.PLAIN })
  | ({Entity}PickerProps<typeof PRICED_KEYS> & { mode: typeof {Entity}PickerModeValues.PRICED; pricedItemId: string });

export const {Entity}Selector = forwardRef<HTMLButtonElement, {Entity}SelectorProps>((props, ref) => {
  if (props.mode === {Entity}PickerModeValues.PRICED) {
    const { mode, pricedItemId, ...rest } = props;
    return <Select<{Entity}SelectFields, typeof PRICED_KEYS> ref={ref} … {...rest} params={{ pricedItemId }} fieldKeys={{ …, additionalKeys: PRICED_KEYS }} />;
  }
  const { mode, ...rest } = props;
  return <Select<{Entity}SelectFields, typeof ADDITIONAL_KEYS> ref={ref} … {...rest} fieldKeys={{ …, additionalKeys: ADDITIONAL_KEYS }} />;
});
```

Callers write the literal: `<{Entity}Selector mode="priced" pricedItemId={itemId} onOptionSelect={(o) => o?.additionals.itemPrice} />`.

---

## Step 5: Frontend — Filter Component

**File**: `src/selectors/{entity}/{Entity}Filter.tsx`
```typescript
import { SelectFilter, type SelectFilterProps } from '@vritti/quantum-ui/Select';
import type { DistributiveOmit } from '@vritti/quantum-ui/types/utility';
import { forwardRef } from 'react';

export type {Entity}FilterProps = DistributiveOmit<SelectFilterProps, 'optionsEndpoint' | 'name'> & { name?: string };

// Pre-configured SelectFilter for {entity} filtering with async search
export const {Entity}Filter = Object.assign(
  forwardRef<HTMLButtonElement, {Entity}FilterProps>((props, ref) => (
    <SelectFilter
      ref={ref}
      name="{entityId}"
      label="{Display Label}"
      placeholder="Select {display label}"
      optionsEndpoint="{prefix}select-api/{entities}"
      fieldKeys={{ valueKey: 'id', labelKey: 'name' }}
      {...props}
    />
  )),
  { displayName: '{Entity}Filter', defaultLabel: '{Display Label}', defaultName: '{entityId}' },
);
```

A filter that reads additionals (e.g. a context page reading the picked option's currency) takes the same field map
and `as const` keys: `SelectFilterProps<{Entity}SelectFields, typeof ADDITIONAL_KEYS>`, and the page reads it via
`useContextState<{Entity}Option>()`.

**File**: `src/selectors/{entity}/index.ts`
```typescript
export { {Entity}Filter, type {Entity}FilterProps } from './{Entity}Filter';
export { type {Entity}Option, {Entity}Selector, type {Entity}SelectorProps } from './{Entity}Selector';
```

Microfrontends that expose selectors to the host (e.g. commerce-mf → core-web `RemoteSelectors`) add the new one to
their module-federation exposes and the host's remote wrapper.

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
- [ ] Additionals typed: field map in `src/schemas/{entity}.ts`, keys `as const`, `{Entity}Option` exported
- [ ] Named inputs, `params` omitted from props; `mode` (fixed literals) when callers need different additionals
- [ ] Defaults before `{...props}`, `optionsEndpoint` / `fieldKeys` / `params` after; destructure only own inputs + `mode`
- [ ] No guards on `additionals` reads at call sites
- [ ] `export const` for components
- [ ] `forwardRef` with `displayName`
- [ ] Filter uses `Object.assign` for `displayName` + `defaultLabel` + `defaultName`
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
