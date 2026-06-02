# Coding Standards — React / TypeScript / GraphQL

## Table of Contents

- [Part 1 — Introduction](#part-1--introduction)
- [Part 2 — Naming Convention](#part-2--naming-convention)
- [Part 3 — Code Structure and Layout](#part-3--code-structure-and-layout)
- [Part 4 — TypeScript Guidelines](#part-4--typescript-guidelines)
- [Part 5 — React-Specific Guidelines](#part-5--react-specific-guidelines)
- [Part 6 — GraphQL Guidelines](#part-6--graphql-guidelines)
- [Part 7 — Commenting Guidelines](#part-7--commenting-guidelines)
- [Part 8 — Control Flow and Error Handling](#part-8--control-flow-and-error-handling)
- [Part 9 — Security Practices](#part-9--security-practices)
- [Part 10 — Tool and Build Settings](#part-10--tool-and-build-settings)
- [Part 11 — Testing Practices](#part-11--testing-practices)
- [Part 12 — Review and Approval Process](#part-12--review-and-approval-process)

---

## Part 1 — Introduction

This page describes the preferred coding standard based on industry best practices for React, TypeScript, and GraphQL. This standard shall be applied during the review process and each found issue shall be addressed with the corresponding item provided in this document.

It applies to two projects:

- **bh-frontend** — React micro-frontend application (React 19, TypeScript strict mode, Redux Toolkit + RTK Query, MUI, Vite, Module Federation).
- **bh-bff-assets** — Node.js GraphQL Backend-for-Frontend (federated GraphQL schema, `graphql-code-generator`, WebSocket subscriptions).

### 1.1 Motivation

Why do we need our own coding standard?

Some of the pros:

- Helps us understand our own code; easy to distinguish and develop.
- Improves readability and maintenance.
- Creates a common development environment.
- Prevents whole classes of runtime bugs unique to React and TypeScript: incorrect hook dependency arrays, missing null checks on GraphQL responses, type-unsafe Redux selectors.
- Reduces onboarding time for contributors joining the micro-frontend ecosystem.

Some of the cons:

- Kills creativity.
- Reviews must be completed according to the coding standard all the time.
- Requires developing and maintaining the standard and a checker script.

### 1.2 Purpose

Ensure consistency, readability, and maintainability across codebases written in React, TypeScript, and GraphQL.

### 1.3 Scope

Applies to all code in `bh-frontend` and `bh-bff-assets`, covering React components, custom hooks, utility functions, Redux state management, GraphQL schema definitions, resolvers, generated type files, and tests.

### 1.4 Audience

Frontend developers, BFF developers, code reviewers, architects, and contributors.

---

## Part 2 — Naming Convention

### 2.1 Vocabulary

A clean English vocabulary must be chosen while writing source code.

Abbreviations are allowed only when universally understood in the domain (e.g. `id`, `url`, `api`, `ip`). Project-specific domain terms (e.g. `bhc`, `ibn`, `sra`, `mfe`) must be defined in a project glossary so reviewers can evaluate names without prior context.

Public interfaces (exported component props, hook signatures, GraphQL schema fields) must be discussed with a wider audience to reduce future maintenance costs.

### 2.2 Type-encoding prefixes must be avoided

Hungarian notation must not be used. Do not prefix variable names with their type (`strName`, `bIsActive`, `arrItems`, `nCount`). TypeScript types convey this information without encoding it in the name.

### 2.3 Encrypted parameter names and abbreviations that are not obvious must be avoided

Acceptable:
```ts
const deviceId = device.id;
const networkInterface = getActiveInterface();
```

Must be avoided:
```ts
const dvId = device.id;
const nif = getActiveInterface();
```

### 2.4 Self-descriptive parameter names must be used

Names must communicate intent without requiring the reader to inspect the implementation.

Acceptable:
```ts
const isLoading = true;
const selectedDeviceId = device.id;
function handleRebootConfirm() { ... }
```

### 2.5 Single-letter names except for loop indices and generic type parameters must be avoided

Single-letter names are acceptable only for:
- Loop counters: `i`, `j`, `k`
- Generic type parameters: `T`, `K`, `V`, `E`

### 2.6 Directory Names

| Context | Convention | Examples |
|---------|-----------|---------|
| React component folders | `PascalCase` | `DeviceSidePanel/`, `AppToolbar/`, `TopologyMap/` |
| Utility/helper folders | `camelCase` | `utils/`, `cookieHelpers/`, `networkDiscovery/` |
| Redux feature folders | `camelCase` | `devices/`, `discovery/`, `topology/` |
| GraphQL schema domains (bff) | `camelCase` | `inventory/`, `deviceAccess/`, `topology/` |

Directory names must reflect their contents. Readability takes priority over brevity.

### 2.7 File Names

All source files must use the conventions in the table below. The file name and the primary export it contains must match.

| Type | Convention | Example |
|------|-----------|---------|
| **2.7.1** React component | `PascalCase.tsx` | `DeviceSidePanel.tsx` |
| **2.7.2** Custom hook | `useCamelCase.tsx` | `useDevicePendingOperations.tsx` |
| **2.7.3** Utility / helper | `camelCaseUtils.ts` or `PascalCase.ts` | `deviceSidePanelUtils.ts`, `IpUtils.ts` |
| **2.7.4** Emotion / MUI styles | `ComponentNameStyles.ts` | `NotificationStyles.ts` |
| **2.7.5** TypeScript types / interfaces | `ComponentNameTypes.ts` | `DialogTypes.ts` |
| **2.7.6** Test ID constants | `ComponentNameTestIds.ts` | `DeviceSidePanelTestIds.ts` |
| **2.7.7** Unit test file | `FileName.spec.tsx` or `FileName.spec.ts` | `AppToolbar.spec.tsx` |
| **2.7.8** Redux slice | `featureNameSlice.ts` | `commonSlice.ts`, `devicesSlice.ts` |
| **2.7.9** Redux selectors | `selectors.ts` (per feature folder) | `src/redux/devices/selectors.ts` |
| **2.7.10** RTK Query service | `featureNameService.ts` | `devicesService.ts`, `discoveryService.ts` |
| **2.7.11** Generated files | `name.generated.ts` — never edit manually | `gql_asset_types.generated.ts` |
| **2.7.12** GraphQL schema (bff) | `schema.graphqls` (one per domain folder) | `inventory/schema.graphqls` |
| **2.7.13** GraphQL resolver (bff) | `resolverName.ts` | `resolvers/Query/getAllDevices.ts` |

### 2.8 Function and Method Names

`camelCase` is required. Function names must be a verb–noun pair that describes what the function does.

Acceptable:
```ts
function getDevice(id: string) { ... }
function handleRebootConfirm() { ... }
function parseFeatureFlags(raw: string) { ... }
```

Must be avoided:
```ts
function device(id: string) { ... }    // missing verb
function doThing() { ... }             // vague verb
function handle() { ... }             // missing noun
function rfp(raw: string) { ... }     // cryptic abbreviation
```

### 2.9 React Component Names

`PascalCase` is required. The exported component identifier and the file name must match.

Acceptable:
```tsx
// File: DeviceSidePanel.tsx
export const DeviceSidePanel: React.FC<DeviceSidePanelProps> = ({ ... }) => { ... };
```

Must be avoided:
```tsx
// File: DeviceSidePanel.tsx
export const deviceSidePanel = ({ ... }) => { ... };  // camelCase component name
export default ({ ... }) => { ... };                   // anonymous default export
```

### 2.10 TypeScript Types and Interfaces

#### 2.10.1 Use `interface` for object shapes that describe a contract or props

```ts
interface DeviceSidePanelProps {
  deviceId: string;
  isOpen: boolean;
  onClose: () => void;
}
```

#### 2.10.2 Use `type` for union types, intersection types, mapped types, and aliases for complex generics

```ts
type OperationType = DeviceOperationType | DiscoveryOperationType;
type DeviceMap = Record<string, InventoryDevice>;
```

#### 2.10.3 Enum names must use `PascalCase`; enum values must use `UPPER_SNAKE_CASE`

```ts
enum DeviceOperationError {
  CERT_ERROR = 'CERT_ERROR',
  AUTH_FAILED = 'AUTH_FAILED',
  TIMEOUT = 'TIMEOUT',
}
```

#### 2.10.4 Prefer TypeScript enums or `as const` objects over raw string literals for domain-specific values

Acceptable:
```ts
const DeviceStatus = { ONLINE: 'ONLINE', OFFLINE: 'OFFLINE' } as const;
type DeviceStatus = (typeof DeviceStatus)[keyof typeof DeviceStatus];
```

Must be avoided:
```ts
if (device.status === 'online') { ... }  // raw string literal
```

### 2.11 Constant Names

- Module-level exported constants: `UPPER_SNAKE_CASE`
- GraphQL query / mutation string constants: `UPPER_SNAKE_CASE` with `_QUERY` suffix for queries
- GraphQL fragment string constants: `UPPER_SNAKE_CASE` with `_FRAGMENT` suffix

Acceptable:
```ts
export const DEFAULT_POLLING_INTERVAL_MS = 30_000;
const GET_DEVICE_DETAILS_QUERY = `query GetDevice($id: ID!) { ... }`;
const ASSET_MUTATION_RESPONSE_FRAGMENT = `fragment AssetsMutationResponseFields on ...`;
```

### 2.12 React Props

Props interface names must be `ComponentNameProps`. Prop names use `camelCase`.

- Boolean props must be prefixed with `is`, `has`, `can`, or `should`: `isLoading`, `hasError`, `canEdit`.
- Callback props must be prefixed with `on`: `onClose`, `onConfirm`, `onDeviceSelect`.

### 2.13 Event Handlers

- Internal handler functions (defined inside a component or hook): `handleXxx`
- Props that accept a handler: `onXxx`

Acceptable:
```tsx
function handleRebootConfirm() {
  dispatch(rebootDevice(deviceId));
}

<RebootConfirmationDialog onConfirm={handleRebootConfirm} />
```

### 2.14 Redux Naming

| Artefact | Convention | Example |
|---------|-----------|---------|
| Slice file | `featureNameSlice.ts` | `devicesSlice.ts` |
| Slice name (string) | `camelCase` | `'devices'` |
| Action creators | `camelCase` | `setSelectedDevice`, `clearNotifications` |
| Selectors | `selectXxx` | `selectInventory`, `selectBulkOperationStatus` |
| Typed dispatch hook | `useAppDispatch` | from `src/redux/hooks.ts` |
| Typed selector hook | `useAppSelector` | from `src/redux/hooks.ts` |

The raw `useDispatch` and `useSelector` from `react-redux` must never be used directly. Always use the typed wrappers exported from `src/redux/hooks.ts`.

### 2.15 GraphQL Operation Names

#### 2.15.1 Query operations must use `PascalCase` starting with `Get`

```graphql
query GetAllDevices { ... }
query GetDevice($id: ID!) { ... }
query GetTopology { ... }
```

#### 2.15.2 Mutation operations must use `PascalCase` starting with an action verb

```graphql
mutation AcceptCertificate($input: AcceptCertificateInput!) { ... }
mutation DeleteDevice($id: ID!) { ... }
mutation UpdateIPv4($id: ID!, $ipv4: IPv4Input!) { ... }
```

#### 2.15.3 Fragment names use `PascalCase` with a `Fields` suffix on the type name

```graphql
fragment AssetsMutationResponseFields on AssetsMutationResponse { ... }
fragment BulkMutationResponseFields on BulkOperationStatus { ... }
```

#### 2.15.4 GraphQL variable names use `camelCase`

```graphql
mutation AcceptCertificate($deviceId: ID!, $input: AcceptCertificateInput!)
```

#### 2.15.5 Schema types (bh-bff-assets) use `PascalCase`; field names use `camelCase`

```graphql
type InventoryDevice {
  id: ID!
  hostName: String
  ipAddress: String
  currentStatus: DeviceCurrentStatus
}

input AcceptCertificateInput {
  deviceId: ID!
  certificateFingerprint: String!
}
```

### 2.16 RTK Query Hook Names

RTK Query auto-generates typed hooks from service definitions. The generated names must not be renamed or re-exported under different names.

| Hook type | Generated pattern | Example |
|-----------|------------------|---------|
| Query | `useXxxQuery` | `useGetAllDevicesQuery` |
| Lazy query | `useLazyXxxQuery` | `useLazyGetDeviceDetailsQuery` |
| Mutation | `useXxxMutation` | `useAcceptCertificateMutation` |

### 2.17 Styled Component / Emotion Names

Styled components defined with Emotion or MUI's `styled()` must:
- Use `PascalCase` prefixed with `Styled`
- Live in the corresponding `ComponentNameStyles.ts` file

Acceptable:
```ts
// NotificationStyles.ts
export const StyledNotificationWrapper = styled(Box)({ ... });
export const StyledNotificationTitle = styled(Typography)({ ... });
```

---

## Part 3 — Code Structure and Layout

### 3.1 Project Layout

The `src/` directory is organized by concern:

```
src/
├── assets/          Static images and SVG icons
├── colors/          Theme colour tokens
├── components/      Feature components (PascalCase folders)
├── constants/       Project-wide constant values
│   ├── numbers.ts   Numeric constants (timeouts, sizes, limits)
│   ├── strings.ts   String constants (test ID prefixes, paths)
│   ├── applications.ts
│   ├── assets.ts
│   ├── featureToggles.ts
│   └── topologyMap.ts
├── locales/         i18n translation files
├── mocks/           MSW handlers and mock data
├── models/          Domain interfaces, enums, and generated GQL types
├── pages/           Page-level components (one folder per route)
├── redux/           Redux store, slices, selectors, RTK Query services
│   ├── store.ts
│   ├── hooks.ts     Typed useAppDispatch / useAppSelector
│   ├── api/         graphqlApi.ts, axiosBaseQuery.ts, services/
│   ├── common/
│   ├── devices/
│   ├── discovery/
│   ├── topology/
│   └── ibn/
├── theme/           MUI theme configuration
└── utils/           Cross-cutting utility functions
```

### 3.2 Component Layout

Components follow a co-location pattern. Every artefact related to a component lives inside its folder:

```
ComponentName/
├── ComponentName.tsx              Main component file
├── ComponentNameStyles.ts         Emotion/MUI styled components
├── ComponentNameTypes.ts          Props interface and supporting types
├── ComponentNameTestIds.ts        data-testid string constants
├── ComponentName.spec.tsx         Unit tests
├── hooks/                         Component-scoped custom hooks
│   ├── useHookOne.tsx
│   └── useHookTwo.tsx
├── utils/                         Component-scoped helper functions
│   └── componentNameHelpers.ts
└── SubComponent/                  Nested sub-components follow the same pattern
    ├── SubComponent.tsx
    └── SubComponentStyles.ts
```

### 3.3 Indentation and Formatting

All formatting is enforced by Prettier. The configuration in `.prettierrc` is authoritative and must not be overridden per-file. Key rules:

| Rule | Value |
|------|-------|
| Indentation | 2 spaces (no tabs) |
| Quotes | Single quotes |
| Semicolons | Required |
| Trailing commas | ES5 (objects, arrays, parameters) |
| Max line length | 120 characters |
| Line endings | CRLF |
| Bracket spacing | `{ value }` not `{value}` |

Run `yarn format` to apply formatting. The Husky pre-commit hook enforces this automatically via lint-staged.

### 3.4 Import Organization

Import ordering is enforced by `eslint-plugin-simple-import-sort`. Imports must be arranged in three groups, separated by a blank line:

1. **External packages** — alphabetical
2. **Internal `src/` absolute-path imports** — alphabetical
3. **Relative imports** — alphabetical

Acceptable:
```ts
import { useEffect } from 'react';
import { useTranslation } from 'react-i18next';

import { useAppDispatch } from 'src/redux/hooks';
import { selectInventory } from 'src/redux/devices/selectors';

import { DeviceSidePanelTestIds } from './DeviceSidePanelTestIds';
import { StyledPanel } from './DeviceSidePanelStyles';
```

Barrel files (`index.ts` re-exporting many symbols) must not be created. Import directly from the source file.

### 3.5 Magic Numbers Are Not Allowed

#### 3.5.1 Do not embed unexplained numeric literals directly in code (except 0, 1, or -1)

Must be avoided:
```ts
setTimeout(fetchDevices, 30000);
if (devices.length > 500) { ... }
```

#### 3.5.2 Define every constant in `src/constants/numbers.ts` or a local named `const` with a meaningful identifier

Acceptable:
```ts
// src/constants/numbers.ts
export const DEVICE_POLLING_INTERVAL_MS = 30_000;
export const MAX_DISPLAYABLE_DEVICES = 500;

// usage
setTimeout(fetchDevices, DEVICE_POLLING_INTERVAL_MS);
if (devices.length > MAX_DISPLAYABLE_DEVICES) { ... }
```

#### 3.5.3 Explain the business rationale for non-trivial constants in a comment

```ts
// 30 s matches the server-side subscription keepalive interval
export const WS_KEEPALIVE_MS = 30_000;
```

#### 3.5.4 Repeated literals must be refactored into a shared constant

If the same literal appears in more than one place, it must be extracted.

### 3.6 Declaration and Initialization

Variables must be declared and initialized in one statement. Prefer `const` over `let`. Never use `var`.

Acceptable:
```ts
const timeoutMs = DEFAULT_POLLING_INTERVAL_MS;
```

Must be avoided:
```ts
let timeoutMs: number;
timeoutMs = DEFAULT_POLLING_INTERVAL_MS;
```

TypeScript type inference is preferred. Explicit type annotations are required only when:
- Inference is insufficient or misleading
- Clarifying intent at a public API boundary (exported function return types)

### 3.7 Unused Declarations and Dead Branches

#### 3.7.1 Unused parameters are not allowed

TypeScript `noUnusedParameters` is enabled. If a parameter signature is externally imposed and the parameter is genuinely unused, prefix it with `_`:

```ts
// Externally imposed signature — _parent unused by design
export const getAllDevices: NonNullable<QueryResolvers['getAllDevices']> =
  async (_parent, _args, { authHeader, networkID }) => { ... };
```

#### 3.7.2 Dead code must be removed

Dead code includes:
- Commented-out code blocks
- Unreachable branches (`if (false)`, code after `return`)
- Feature flags that have been fully rolled out and removed from the toggle system

Product or environment variations must be handled through `.env` files and Vite environment variables, not inline conditional compilation.

---

## Part 4 — TypeScript Guidelines

### 4.1 Strict Mode Is Required

`"strict": true` must remain enabled in `tsconfig.json`. The following flags must also remain enabled:

| Flag | Purpose |
|------|---------|
| `noUnusedLocals` | Error on unused local variables |
| `noUnusedParameters` | Error on unused function parameters |
| `noFallthroughCasesInSwitch` | Prevent missing `break` in switch |
| `strictNullChecks` | (included in `strict`) Never assume non-null |

These settings must not be disabled per-file with `// @ts-nocheck` or `// @ts-ignore` unless there is a documented, time-boxed reason.

### 4.2 `any` Type

The `any` type is strongly discouraged. ESLint warns via `@typescript-eslint/no-explicit-any`.

- Use `unknown` for values whose type is genuinely unknown, and narrow with type guards.
- Use proper generics when the type varies by call site.
- If `any` is unavoidable (e.g. third-party library without types), add a suppression comment with a justification:

```ts
// eslint-disable-next-line @typescript-eslint/no-explicit-any
const rawPayload = event.data as any;  // third-party WS event, no type definitions available
```

### 4.3 Type Assertions

`as T` must not be used to silence a type error. Type assertions are only acceptable when the developer has external knowledge the compiler cannot verify (e.g. parsing a known-shape JSON response).

When narrowing is required, prefer a type guard:

```ts
function isInventoryDevice(value: unknown): value is InventoryDevice {
  return typeof value === 'object' && value !== null && 'id' in value;
}
```

### 4.4 Generics

Use descriptive names for multi-parameter generics:

```ts
function gqlQuery<TArgs, TResponse>(config: GraphQLConfig<TArgs, TResponse>) { ... }
```

Single-parameter generics may use `T`:

```ts
function identity<T>(value: T): T { return value; }
```

---

## Part 5 — React-Specific Guidelines

### 5.1 Functional Components Only

Class components must not be used in new code. All components must be written as functions.

Acceptable:
```tsx
export const DeviceSidePanel: React.FC<DeviceSidePanelProps> = ({ deviceId, onClose }) => {
  return <Box>...</Box>;
};
```

Must be avoided:
```tsx
class DeviceSidePanel extends React.Component<DeviceSidePanelProps> { ... }
```

### 5.2 Props Interface

Props must be defined as a named `interface` with the `ComponentNameProps` convention. Avoid spreading `{...rest}` unless building a generic pass-through wrapper component.

```tsx
interface AppToolbarProps {
  title: string;
  isSearchVisible: boolean;
  onMenuToggle: () => void;
}

export const AppToolbar: React.FC<AppToolbarProps> = ({ title, isSearchVisible, onMenuToggle }) => { ... };
```

### 5.3 Custom Hooks for Logic Extraction

Business logic and side-effects must be extracted into custom hooks. A component file must contain only:
- JSX rendering
- Event handler wiring (calling hooks or dispatching actions)

Everything else — data fetching, derived state, subscriptions, side-effects — belongs in a `useXxx` hook.

### 5.4 State Management

| State type | Where it lives |
|-----------|--------------|
| Local UI state (modal open, form value) | `useState` inside the component or hook |
| Domain state shared across components | Redux slice |
| Server cache state | RTK Query (auto-managed) |
| Cross-MFE shared state | Redux with `injectReducer` via the MFE integration point |

Do not use `useReducer` for domain state that belongs in Redux.

### 5.5 Memoization

Use `useMemo` and `useCallback` when:
- A value is passed as a prop to a memoized child component (`React.memo`)
- A computation is demonstrably expensive (profiled, not assumed)
- A callback is listed as a `useEffect` dependency

Do not memoize everything by default. Over-memoization adds complexity without benefit.

### 5.6 Effects

- `useEffect` must list all referenced props, state, and functions in the dependency array.
- Avoid empty dependency arrays (`[]`) for effects that read props or state — they silently capture stale values.
- If an effect must run only once on mount and references only stable refs, document why the dependency array is empty.

### 5.7 JSX Prop Ordering

JSX props must be sorted alphabetically. This is enforced by ESLint `react/jsx-sort-props` with callbacks last and shorthand props first.

Acceptable:
```tsx
<Button
  disabled={isLoading}
  size="small"
  variant="contained"
  onClick={handleConfirm}
/>
```

---

## Part 6 — GraphQL Guidelines

### 6.1 Schema Design (bh-bff-assets)

One `schema.graphqls` file per domain folder. All types, queries, mutations, and subscriptions for a given domain belong in that domain's file.

```
src/schema/
├── base/schema.graphqls          Scalar types, shared base types
├── inventory/schema.graphqls     InventoryDevice, GetAllDevices, DeleteDevice
├── discovery/schema.graphqls     DiscoveryProfile, StartDiscovery
├── topology/schema.graphqls      TopologyNode, GetTopology
├── deviceAccess/schema.graphqls  Credentials, AcceptCertificate
└── rbac/schema.graphqls          Permissions, GetPermissions
```

Schema fields must use `camelCase`. Type names must use `PascalCase`.

### 6.2 Query and Mutation String Constants (bh-frontend)

GraphQL operation strings are defined as module-level constants in the RTK Query service file for their domain. They must never be inlined at the call site.

```ts
// src/redux/api/services/devicesService.ts

const GET_DEVICE_DETAILS_QUERY = `
  query GetDevice($id: ID!) {
    getDevice(id: $id) {
      id
      hostName
      ipAddress
      currentStatus
    }
  }
`;

const DELETE_DEVICE = `
  mutation DeleteDevice($id: ID!) {
    deleteDevice(id: $id) {
      ...AssetsMutationResponseFields
    }
  }
  ${ASSET_MUTATION_RESPONSE_FRAGMENT}
`;
```

### 6.3 Fragment Reuse

Shared field sets that appear in more than one operation must be extracted into a fragment constant.

- Constant name: `UPPER_SNAKE_CASE` with `_FRAGMENT` suffix
- Fragment type name: `PascalCase` with `Fields` suffix

```ts
const ASSET_MUTATION_RESPONSE_FRAGMENT = `
  fragment AssetsMutationResponseFields on AssetsMutationResponse {
    success
    errors { deviceId message }
  }
`;
```

### 6.4 Code Generation

TypeScript types for GraphQL schemas are generated via `graphql-code-generator` (configured in `codegen.ts`).

- Generated files carry the `.generated.ts` suffix and must never be edited manually.
- Re-run codegen after any change to a `schema.graphqls` file: `yarn codegen`.
- Frontend generated types live in `src/models/gql_asset_types.generated.ts`.
- BFF generated types live in `src/schema/types.generated.ts` and `src/schema/resolvers.generated.ts`.

### 6.5 RTK Query Integration

All GraphQL requests from `bh-frontend` must go through the project's typed wrappers defined in `src/redux/api/axiosBaseQuery.ts`:

| Wrapper | Use for |
|---------|---------|
| `gqlQuery` | Queries with standard caching |
| `gqlMutation` | Mutations |
| `gqlWithCache` | Queries with custom cache key logic |

Do not use raw `fetch`, `axios`, or `graphql-request` directly for GraphQL operations.

```ts
getAllDevices: builder.query(
  gqlQuery<unknown, InventoryDevice[]>({
    resolverName: 'getAllDevices',
    query: GET_ALL_DEVICES_QUERY,
    providesTags: 'InventoryDevices',
  })
),
```

### 6.6 Cache Tags

Every RTK Query endpoint must declare cache tags:

- Queries: `providesTags`
- Mutations: `invalidatesTags`

Tag type strings are defined centrally in `src/redux/api/graphqlApi.ts`. Do not introduce inline string tags at the call site.

```ts
getDeviceDetails: builder.query(
  gqlQuery<{ id: string }, InventoryDevice>({
    resolverName: 'getDevice',
    query: GET_DEVICE_DETAILS_QUERY,
    providesTags: (_result, _error, { id }) => [{ type: 'InventoryDeviceDetails', id }],
  })
),

deleteDevice: builder.mutation(
  gqlMutation<{ id: string }, AssetsMutationResponse>({
    resolverName: 'deleteDevice',
    query: DELETE_DEVICE,
    invalidatesTags: ['InventoryDevices'],
  })
),
```

### 6.7 WebSocket Subscriptions

Subscription WebSocket clients are defined in `src/wsClient.ts`. Use the existing `wsClientAsset` instance for the asset service. Do not create additional WebSocket clients for the same backend service.

### 6.8 Resolver Structure (bh-bff-assets)

- One TypeScript file per resolver, placed under `src/schema/{domain}/resolvers/Query/` or `resolvers/Mutation/` or `resolvers/Subscription/`.
- The exported resolver function must use the generated `QueryResolvers` / `MutationResolvers` type.
- Business logic beyond simple data mapping must be extracted into a separate service or helper function — not inlined in the resolver.

Acceptable:
```ts
// src/schema/inventory/resolvers/Query/getAllDevices.ts

export const getAllDevices: NonNullable<QueryResolvers['getAllDevices']> =
  async (_parent, _args, { authHeader, networkID }) => {
    const response = await inventoryClient.getDevices({ authHeader, networkID });
    return response.map(parseDeviceProperties);
  };
```

---

## Part 7 — Commenting Guidelines

### 7.1 Exported public APIs shall provide TSDoc-style comments

Exported hooks, utility functions, and component props interfaces that are not self-explanatory must have a `/** ... */` comment describing what they do, their parameters, and return value.

```ts
/**
 * Returns the list of pending operations for the given device,
 * along with a flag indicating whether any are in progress.
 */
export function useDevicePendingOperations(deviceId: string) { ... }
```

A well-written implementation should not require inline comments. Add a comment only when the **why** is non-obvious: a hidden constraint, a workaround for a third-party bug, or a non-intuitive algorithmic choice.

### 7.2 Do not explain what the code does

Comments that restate what the code already says add noise and rot as the code evolves.

Must be avoided:
```ts
// Increment the counter
count++;

// Call the fetch function
fetchDevices();
```

### 7.3 ASCII Art shall not be used

Decorative comment borders, box drawings, and banner comments must not be used.

---

## Part 8 — Control Flow and Error Handling

### 8.1 Promise rejections must be handled

Every `async` call must be awaited inside a `try/catch`, or the returned `Promise` must have a `.catch()` handler. Unhandled rejections surface as runtime errors and must be treated with the same severity.

Acceptable:
```ts
try {
  await deleteDevice({ id: deviceId });
} catch (error) {
  dispatch(setNotification({ type: 'error', message: t('deleteDevice.error') }));
}
```

### 8.2 Error Boundaries

Page-level components must be wrapped in a React Error Boundary to prevent unhandled render errors from crashing the entire application.

### 8.3 RTK Query error handling

Always destructure and check the full result shape from RTK Query hooks. Do not assume `data` is defined.

Acceptable:
```tsx
const { data: devices, isLoading, error } = useGetAllDevicesQuery({});

if (isLoading) return <Spinner />;
if (error) return <ErrorMessage />;
if (!devices) return null;
```

Must be avoided:
```tsx
const { data } = useGetAllDevicesQuery({});
return <DeviceList devices={data.items} />;  // data may be undefined
```

### 8.4 No label-based control flow

`break <label>` and `continue <label>` must not be used. Use early returns, extracted functions, or array methods to express the same logic.

---

## Part 9 — Security Practices

### 9.1 `dangerouslySetInnerHTML` is forbidden

`dangerouslySetInnerHTML` must not be used unless the content has been sanitized server-side and the usage has been explicitly reviewed and approved. Use React's standard rendering instead.

### 9.2 Environment variables

- Sensitive configuration (API keys, secrets, internal hostnames) must be stored in `.env` files and must not be committed to version control.
- Only variables prefixed with `VITE_` are included in the browser bundle. Never put secrets in `VITE_`-prefixed variables.
- Access environment variables through `import.meta.env.VITE_*` only from files under `src/`.

### 9.3 Authentication tokens

Tokens must never be stored in `localStorage` or `sessionStorage`. Use the existing `cookieHelpers` utilities (`src/utils/cookieHelpers/`) to read tokens from HTTP-only cookies.

### 9.4 Input validation

All user-controlled input (form fields, URL parameters, file uploads) must be validated and sanitized before being sent to a GraphQL mutation or REST endpoint.

---

## Part 10 — Tool and Build Settings

### 10.1 TypeScript Compiler

`"strict": true` must remain enabled. Absolute path imports are configured via the `src/*` path alias in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "paths": { "src/*": ["./src/*"] }
  }
}
```

Do not weaken compiler flags to resolve type errors — fix the types instead.

### 10.2 ESLint

All ESLint **errors** block the build. ESLint **warnings** (e.g. `@typescript-eslint/no-explicit-any`, import sort) must be resolved before a branch is merged.

The CI gate must run `eslint --max-warnings 0`.

ESLint is configured with the flat config format (`eslint.config.js`). Per-file `/* eslint-disable */` overrides are allowed only with a justification comment, and must be removed when no longer needed.

### 10.3 Prettier

Formatting is enforced by Prettier and checked in CI. The Husky pre-commit hook runs Prettier via lint-staged on staged files.

Run `yarn format` to format the entire workspace before raising a pull request.

### 10.4 Build Configurations

| Script | Purpose |
|--------|---------|
| `yarn dev` | Development server with HMR (Hot Module Replacement) |
| `yarn build` | Production build — minified, no source maps exposed |
| `yarn preview` | Preview the production build locally |
| `yarn codegen` | Regenerate GraphQL TypeScript types from schema |
| `yarn lint` | Run ESLint |
| `yarn format` | Run Prettier |

Environment-specific configuration is provided through:
- `.env` — Shared defaults
- `.env.staging` — Staging overrides
- `.env.production` — Production overrides

---

## Part 11 — Testing Practices

The source code should be easily unit-testable. Components and hooks must be designed so that their logic can be exercised without a real network, browser environment, or live Redux store.

### 11.1 Framework

- **Test runner:** Jest 30
- **Component testing:** `@testing-library/react`
- **DOM matchers:** `@testing-library/jest-dom`
- **User interactions:** `@testing-library/user-event`
- **API mocking:** MSW v2

Test files are co-located with their source file using the `.spec.tsx` / `.spec.ts` extension.

```
DeviceSidePanel.tsx
DeviceSidePanel.spec.tsx
```

### 11.2 Test Helper

Use `renderWithProviders()` from `src/utils/testing.tsx` to render components under test. This helper wraps the component with the Redux store, MUI theme, and permission providers. Do not manually assemble providers in individual test files.

```tsx
import { renderWithProviders } from 'src/utils/testing';

test('shows device hostname', () => {
  renderWithProviders(<DeviceSidePanel deviceId="d-1" />);
  expect(screen.getByText('device-hostname')).toBeInTheDocument();
});
```

### 11.3 Mock Strategy

Use MSW handlers for API and GraphQL mocks. Define handlers in `src/mocks/` and activate them via the MSW server setup in `jest.setup.ts`.

Do not mock Redux slice internals directly. Test components against a real (in-memory) Redux store populated with fixture data.

### 11.4 Test IDs

Always query elements using `data-testid` attributes. Test ID strings must be defined in the component's `ComponentNameTestIds.ts` file — never hard-coded inline in tests.

Acceptable:
```ts
// DeviceSidePanelTestIds.ts
export const DeviceSidePanelTestIds = {
  closeButton: 'device-side-panel-close-button',
  hostname: 'device-side-panel-hostname',
} as const;

// DeviceSidePanel.spec.tsx
screen.getByTestId(DeviceSidePanelTestIds.closeButton);
```

Must be avoided:
```ts
screen.getByTestId('close-btn');           // magic string not in TestIds file
document.querySelector('.MuiButton-root'); // CSS selector — fragile
```

### 11.5 Coverage

Core business logic — custom hooks, utility functions, and Redux selectors — must have unit test coverage. Pure rendering components with no logic are lower priority. CI enforces a minimum coverage threshold defined in `jest.config.cjs`.

---

## Part 12 — Review and Approval Process

### 12.1 Code Review Checklist

The following checklist shall be applied before delivery:

> *(Link to team Confluence code review checklist — align with the C/C++ standard entry: 05.3 Code Review Checklist)*

### 12.2 Design Review Checklist

The following checklist shall be applied before delivery:

> *(Link to team Confluence design review checklist — align with the C/C++ standard entry: 05.1 Design Review Checklist(s))*

### 12.3 Merge and Branching Strategy

#### 12.3.1 Branch names

Branch names are all-lowercase and use `_` as a word separator, prefixed by JIRA ticket or `username/description`:

```
gitaram.kanawade/add-topology-filter
bhno-4620/improve-elk-layout
```

#### 12.3.2 Commit message format

Commits must follow the Conventional Commits specification with an optional JIRA ticket appended. Use `yarn cmt` (Commitizen) to compose commit messages interactively.

```
feat(topology view): improve readability using new algs [BHNO-4620]
fix(datagrid toolbar): fix toolbar margin after deps update [BHNO-4877]
chore(deps): update dependency @puppeteer/browsers to v2.13.2
```

**Allowed commit types:**

| Type | When to use |
|------|------------|
| `feat` | New feature visible to users |
| `fix` | Bug fix |
| `chore` | Maintenance, dependency updates, tooling |
| `refactor` | Code change that neither adds a feature nor fixes a bug |
| `test` | Adding or updating tests |
| `docs` | Documentation changes only |
| `perf` | Performance improvement |

#### 12.3.3 Integration branches

Long-lived integration branches that aggregate multiple features before a release must end with `_int`:

```
q3_release_int
bhno-sprint42_int
```

#### 12.3.4 Release process

1. Ensure all feature branches are merged to `master`.
2. Run `yarn release` — this bumps the version, tags the commit, and generates `CHANGELOG.md` from conventional commit messages.
3. Push with `git push --follow-tags`.
4. Do not manually edit `CHANGELOG.md`.
