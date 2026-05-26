# Senior Frontend Architect Roadmap — Deep Concepts

A senior-level reference covering the transition from "I can build features" to "I can architect a system from scratch." Organized around four phases, each going deep into the mental models, decision frameworks, and mechanics that separate senior engineers from architects.

Written for engineers who already have 7+ years of React/JS experience and want the framework to make decisions they've only inherited until now.

---

## Table of Contents

**Phase 1 — Architectural thinking** *(~3 weeks)*
1. [The Boundary Mindset](#1-the-boundary-mindset)
2. [Component Architecture Patterns](#2-component-architecture-patterns)
3. [State Architecture](#3-state-architecture)
4. [Project Structure & Module Boundaries](#4-project-structure--module-boundaries)
5. [API Contract Design](#5-api-contract-design)

**Phase 2 — Performance & quality engineering** *(~3 weeks)*
6. [Rendering Performance](#6-rendering-performance)
7. [Testing Strategy](#7-testing-strategy)
8. [Error Handling & Resilience](#8-error-handling--resilience)

**Phase 3 — System design & tech decisions** *(~3 weeks)*
9. [The Frontend System Design Method](#9-the-frontend-system-design-method)
10. [Tech Stack Decisions](#10-tech-stack-decisions)
11. [Design System Architecture](#11-design-system-architecture)

**Phase 4 — Build to prove it** *(~4 weeks)*
12. [The Full-Stack Build Project](#12-the-full-stack-build-project)

---

## The Mental Reframe

Before any topic, the core reframe that drives the entire roadmap:

> **You're not behind. You've been doing architecture-adjacent work for 7+ years — you just haven't had the vocabulary, mental models, or deliberate practice to connect it all.**

The gap between "senior engineer" and "architect" isn't more skills. It's a shift in what you pay attention to:

| Senior engineer | Architect |
|---|---|
| What components do I need? | Where are the boundaries? |
| Which library should I use? | What problem am I solving, and what are the tradeoffs? |
| Does it work? | Will it work next year when requirements change? |
| Did I follow conventions? | Are these conventions right for this problem? |
| Inherits decisions | Makes and defends decisions |
| Optimizes implementation | Optimizes constraints |

Everything below is about cultivating the right-hand column.

---

## Phase 1 — Architectural Thinking

> Before you learn new tools, you need the mental models architects use to make decisions.

### 1. The Boundary Mindset

The single biggest shift from feature-thinking to architecture-thinking is **drawing boundaries**.

A boundary is a line that says: *"Everything on this side can change without affecting the other side."* That's the entire game of architecture — drawing boundaries in the right places.

Concrete example. You're building a dashboard with a sidebar, header, data table, and chart.

**Feature-thinking:**
```
Dashboard
├── Sidebar
├── Header
├── DataTable
└── Chart
```

All four live inside `Dashboard`, share its state, talk through props drilled from the parent. It works — until the product team says "we want the same table on three other pages" or "the chart needs to load independently." Now you're ripping things apart.

**Boundary-thinking:** ask not "what goes on the screen?" but **"what changes together, and what changes independently?"**

- Sidebar changes when **routes** change
- Header changes when the **user context** changes
- DataTable changes when the **data source** changes
- Chart changes when the **visualization requirements** change

Four different reasons to change → four independent boundaries.

This is the **Single Responsibility Principle** applied at the architecture level. A module/component/service should have one reason to change. When you find yourself making changes to a component "while you're in there" for unrelated reasons, you've found a boundary violation.

#### How to find boundaries in any system

Three diagnostic questions when looking at any system:

1. **What changes together?** Group these.
2. **What changes for different reasons?** Separate these.
3. **What does each piece need to know about the others?** Minimize this interface.

The third question is critical. The width of the interface between two modules is what determines coupling. A module that exposes 30 functions is harder to change than one that exposes 3. The 3-function module isn't simpler — it just hides its complexity behind a narrower contract.

#### Where boundaries usually go in frontend apps

- **Routes** — a top-level boundary; routes change for product reasons
- **Features** — each user-facing feature is a boundary
- **Domain models** — `User`, `Order`, `Invoice` are boundaries
- **Data sources** — REST API vs WebSocket vs local storage are different boundaries
- **UI primitives** — `Button`, `Input`, `Modal` are boundaries (they shouldn't know about your domain)
- **Cross-cutting concerns** — auth, logging, analytics are *aspects* that shouldn't bleed into every feature

When in doubt about whether to split: ask if these two pieces will ever change for different reasons. If yes, split.

### 2. Component Architecture Patterns

The shift from component implementation to component **design**.

#### Composition vs inheritance

React doesn't have inheritance for components in any practical sense. You don't `class MyButton extends Button`. Instead, React's compositional model lets you build complex components by combining simpler ones.

```jsx
// Composition — Button knows nothing about icons
<Button>
  <Icon name="save" />
  Save
</Button>

// vs hypothetical inheritance — Button has to know about every possible feature
<IconButton icon="save">Save</IconButton>
<LoadingButton loading>Save</LoadingButton>
<IconLoadingButton icon="save" loading>Save</IconLoadingButton>
```

Composition scales because new features don't require modifying the base component. Inheritance breaks down as features multiply (the "diamond problem" — what happens when you need icon AND loading AND tooltip?).

**Architectural rule:** When you find yourself adding props for behaviors, ask if the consumer could express the behavior through children. Almost always cleaner.

#### Compound components

A parent exposes related children that share implicit state. The consumer composes them in any layout.

```jsx
<Tabs defaultValue="overview">
  <Tabs.List>
    <Tabs.Tab value="overview">Overview</Tabs.Tab>
    <Tabs.Tab value="details">Details</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel value="overview">...</Tabs.Panel>
  <Tabs.Panel value="details">...</Tabs.Panel>
</Tabs>
```

The state (which tab is active) lives in `Tabs` and is shared with children via context. The consumer doesn't worry about that — they just compose.

This pattern is the foundation of every modern headless UI library (Radix, Reach, Headless UI). The reason: it gives consumers maximum flexibility for layout while the parent owns the behavior.

#### Container/presentational — the modern view

The classic 2015 pattern was: split components into "smart" containers (state, data fetching) and "dumb" presenters (props in, JSX out). Dan Abramov retracted the rigid version after hooks.

The principle survives, refined: **isolate I/O from rendering.**

```jsx
// I/O concern — lives at the edge
function UserPage() {
  const { data, isLoading, error } = useUser();
  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <UserCard user={data} />;
}

// Rendering concern — pure, no dependencies on data fetching
function UserCard({ user }) {
  return <div>...</div>;
}
```

Why this matters: `UserCard` is easy to Storybook, test with mocks, and reuse on other pages. `UserPage` is harder, but it's only one file.

The architectural lever: **push side effects to the edges of your component tree.** Keep the deep tree pure.

#### When to split, when to merge

The hardest call. Two heuristics:

**Split when:**
- A component has two distinct concerns (e.g., fetching + rendering, layout + behavior)
- A piece would be reused elsewhere
- The component exceeds ~150 lines and you're scrolling to find sections
- Two parts of the JSX change for different reasons

**Don't split when:**
- The "abstraction" you'd create has only one consumer
- You'd need to drill 5+ props through the new boundary
- The split would create coordination between the two pieces that exceeds the cost of keeping them together
- It's purely aesthetic — short files aren't a goal

The wrong split creates more coupling than no split. **A bad abstraction is worse than duplication.** This is from Sandi Metz: "duplication is far cheaper than the wrong abstraction." Wait for the third or fourth instance before extracting.

#### Render props (largely superseded)

```jsx
<Mouse>{({ x, y }) => <div>{x},{y}</div>}</Mouse>
```

Pre-hooks, this was how you shared stateful logic. Hooks made it largely obsolete. Still useful when:
- The shared logic needs to control rendering structure
- The pattern is genuinely about composing render output, not just behavior

For most cases, a custom hook is cleaner.

#### Higher-Order Components

```jsx
const ProfilePage = withAuth(Profile);
```

A function that takes a component and returns a new component with added behavior. Largely deprecated in favor of hooks. You'll still see them in older code and some libraries (`connect`, `withRouter`).

Issues with HOCs:
- Prop name collisions (multiple HOCs claiming the same prop)
- Wrapping order matters but isn't visible
- TypeScript inference is harder
- Stack traces become noisy

If you can use a hook, use a hook.

### 3. State Architecture

The decision framework for choosing where state lives.

#### The state taxonomy

The single biggest insight: **not all state is the same kind of state.**

| Kind | Description | Examples | Tool |
|---|---|---|---|
| **Local UI state** | Owned by one component, no one else cares | Form input, modal open/closed, hover | `useState` |
| **Shared UI state** | Multiple components in a subtree need it | Theme, current tab, selected row | Lifted state, Context, or external store |
| **URL state** | Should survive page reload, shareable via link | Filters, pagination, search query, current view | URL params, router state |
| **Server state** | Lives on a server, has cache lifecycle | User profile, list of orders, anything from an API | React Query / SWR / RTK Query |
| **Cross-tab state** | Synchronized across tabs/windows | Authentication, real-time collaboration | localStorage events, BroadcastChannel, or a store with sync |
| **Ephemeral global state** | Truly app-wide, mutable, not derivable | Toasts, modals, audio player | Zustand / Redux / Jotai |

The architect's question: *"What kind of state is this?"* The answer dictates the tool. Most state-management debates collapse once you classify the state correctly.

#### The state colocation principle

**Keep state as close as possible to where it's used.** Lifting state higher than necessary is the single most common architecture mistake.

```jsx
// Bad — count is at App level but only Counter uses it
function App() {
  const [count, setCount] = useState(0);
  return (
    <>
      <HeavySidebar />
      <HeavyHeader />
      <Counter count={count} setCount={setCount} />
    </>
  );
}

// Good — count is local to Counter
function App() {
  return (
    <>
      <HeavySidebar />
      <HeavyHeader />
      <Counter />
    </>
  );
}
```

The bad version re-renders the entire app on every count change. The good version re-renders only the counter. Same behavior, dramatically better performance, simpler code.

**Lift state only when it's actually shared.** Premature lifting is over-engineering.

#### The progression: when to escalate

The state architecture progression, in order of cost:

1. `useState` — start here
2. Lift to nearest common parent — when two siblings need it
3. Context — when prop drilling exceeds 3 levels OR multiple unrelated descendants need it
4. External store (Zustand / Redux) — when context updates cause perf issues OR state is truly app-wide
5. State machines (XState) — when the state has many transitions and current/derived state confusion arises

Each step adds complexity. Only escalate when the previous level breaks. **Don't reach for Redux on day one.**

#### Server state ≠ client state

The state-management mistake most senior engineers have made at least once: using Redux/Zustand for server data. Server data has fundamentally different requirements:

- **Caching** (don't refetch what you have)
- **Deduplication** (multiple components requesting the same data → one request)
- **Stale-while-revalidate** (show stale data immediately, refetch in background)
- **Refetch on focus** (likely-changed data refreshes when user returns)
- **Retry on failure**
- **Polling/realtime**
- **Optimistic updates with rollback**

React Query, SWR, and RTK Query implement all of these. Reimplementing them in Redux thunks is a mistake. **Server state goes in a server-state library. Always.**

This separation alone simplifies most "complex" Redux stores into trivial Zustand stores.

#### Context is dependency injection, not state management

Context provides a value to a subtree. It doesn't:
- Optimize re-renders (changing value re-renders all consumers)
- Have selectors
- Dedupe

For state that updates frequently (e.g., mouse position, scroll position), context creates cascading re-renders. Use an external store with selectors instead.

For state that updates rarely (theme, locale, auth user), context is perfect.

The classic mistake: using Context + useReducer for state that updates 60 times per second. Works for small apps, breaks at scale.

#### State machines for complex flows

When state has many possible transitions (auth flow: idle → loading → success/failure → idle; checkout: cart → shipping → payment → review → confirmation → success), ad-hoc `setState` becomes error-prone. You'll find bugs where invalid transitions happen (loading + success simultaneously).

State machines (XState, or even hand-rolled with `useReducer`) make valid transitions explicit:

```js
const states = {
  idle: { LOGIN: 'loading' },
  loading: { SUCCESS: 'authenticated', FAILURE: 'idle' },
  authenticated: { LOGOUT: 'idle' },
};
```

Any transition not in the table is impossible. Bugs about "weird state combinations" disappear.

Use state machines for: checkout, multi-step forms, auth flows, anything with 4+ states and complex transitions. Don't use them for everything — they have overhead.

### 4. Project Structure & Module Boundaries

Folder structure isn't decoration. It's the most visible architectural decision your team makes.

#### Feature-based vs layer-based

Two dominant philosophies:

**Layer-based:**
```
src/
├── components/     (all components)
├── hooks/          (all hooks)
├── services/       (all API calls)
├── utils/          (helpers)
├── types/          (TS types)
└── pages/          (route entries)
```

**Feature-based:**
```
src/
├── features/
│   ├── auth/       (everything auth-related)
│   ├── orders/     (everything orders-related)
│   └── invoices/
├── shared/         (truly reusable across features)
└── app/            (routing, providers)
```

Layer-based is intuitive at small scale — "where do I put a new util?" is obvious. It fails at large scale because changes typically span multiple layers. Adding an "invoices" feature means touching `components/`, `hooks/`, `services/`, `types/`, `pages/`.

Feature-based scales better. Adding "invoices" means creating `features/invoices/` with its own components, hooks, services, types. The change is colocated. Other engineers can read `features/invoices/` and understand the entire feature without searching the codebase.

The architectural principle: **structure mirrors the way you reason about the system.** If you think in features, structure in features.

#### What goes in `shared/`?

The hard part of feature-based structure. Misuse of `shared/` is how feature-based codebases degrade into layer-based ones.

**Goes in shared:**
- UI primitives (Button, Modal, Input) — your design system layer
- Cross-cutting utilities (date formatting, currency, validators)
- Generic hooks (useDebounce, useLocalStorage)
- Domain-agnostic infrastructure (API client setup, query client setup)

**Does NOT go in shared:**
- Anything that knows about a specific feature
- Domain models that only matter to one feature
- Logic specific to one feature even if "we might reuse it"

**The two-feature rule:** Don't move anything to `shared/` until it's actually used by two features. Premature sharing is premature abstraction.

#### Module boundaries

Inside a feature, files have different scopes. Make this explicit:

```
features/orders/
├── api/               (server calls — public via barrel)
├── components/        (UI for orders)
├── hooks/             (orders-specific hooks)
├── types/             (Order, OrderStatus)
├── utils/             (orders-specific helpers)
└── index.ts           (the feature's public API)
```

Only what's exported from `index.ts` should be importable from outside the feature. Everything else is internal. This makes the feature self-contained and refactorable.

You can enforce this with ESLint rules (`eslint-plugin-boundaries`, `eslint-plugin-import`). For larger orgs, this is genuinely valuable — it prevents creeping dependencies between features.

#### Barrel files — when they help, when they kill

A barrel is an `index.ts` that re-exports from sibling files:

```ts
// features/orders/index.ts
export { OrdersList } from './components/OrdersList';
export { useOrders } from './hooks/useOrders';
export type { Order } from './types';
```

**Help:** Defines the feature's public API. Consumers can `import { OrdersList } from 'features/orders'` without knowing the internal file structure.

**Kill:** Heavy barrels (re-exporting everything from a large module tree) break tree shaking. If your barrel re-exports 50 modules and you only import 1, bundlers may struggle to eliminate the other 49. The 2023+ wave of `"sideEffects": false` and improved bundler tree-shaking helps, but barrels remain a known bundle-size landmine.

**Heuristic:** small barrels for feature public APIs are fine. Avoid barrel files in tight loops (e.g., re-exporting every component from `components/index.ts` — just import directly).

#### Monorepo basics

When you have:
- Multiple apps sharing code (consumer app, admin app, mobile app)
- Multiple teams that need to ship independently
- A design system / shared UI library used across apps

A monorepo (Nx, Turborepo, pnpm workspaces) is often the right answer. Single repo, multiple packages, shared tooling.

The key tradeoff: monorepo gives you atomic changes across packages and consistent tooling, at the cost of more complex build/CI infrastructure. For most orgs with 2-4 apps and 1 shared library, the win is clear. For 1 app, don't bother.

### 5. API Contract Design

Frontend architects don't just consume APIs — they shape them. Even when you don't build the backend, you negotiate the contract.

#### REST conventions worth defending

Most "REST" APIs in the wild are RPC over HTTP. That's fine, but real REST has principles worth defending in design reviews:

- **Resources, not actions.** `POST /orders` to create, not `POST /createOrder`. URLs are nouns; HTTP methods are verbs.
- **Use the right HTTP methods.** GET for safe/idempotent reads. POST to create. PUT to replace. PATCH to update. DELETE to remove.
- **Status codes mean things.** 200 (OK), 201 (Created), 204 (No Content), 400 (Bad Request — client's fault), 401 (Unauthorized — not logged in), 403 (Forbidden — logged in but not allowed), 404 (Not Found), 409 (Conflict), 422 (Unprocessable — validation), 500 (Server Error). Use them right.
- **Use response bodies for errors.** Not just `400 Bad Request`. Return `{ "errors": [{ "field": "email", "code": "INVALID_FORMAT", "message": "..." }] }`. Frontend needs structured errors to render meaningful messages.
- **Idempotency keys for POST.** When the client retries due to network failure, you don't want duplicate orders. The client generates a UUID; the server deduplicates.

These conventions aren't religious — they're practical. They make APIs predictable, debuggable, and CDN-cacheable.

#### Error handling strategy

The thing every API gets wrong: ad-hoc error shapes.

Define an error envelope:

```json
{
  "error": {
    "code": "ORDER_INVALID_STATE",
    "message": "Cannot ship an unpaid order",
    "details": { "orderId": "abc", "currentState": "pending_payment" },
    "requestId": "req_xyz"
  }
}
```

- `code` — machine-readable, stable across versions, used for client logic
- `message` — human-readable, may be shown to users (be careful about i18n)
- `details` — optional structured context
- `requestId` — correlation ID for support requests

Frontend code reads `code` to decide branching, not `message` (which may change). This decouples UX from backend wording.

#### Request/response shaping

A frontend that needs 5 API calls to render a page is poorly served by its API. Two patterns to fix this:

**1. Aggregation at the API layer.** The backend exposes `/dashboard` that returns everything the dashboard needs. Avoids waterfall fetching.

**2. BFF (Backend For Frontend).** A thin server layer between the frontend and the "real" backend. The BFF aggregates and reshapes data for the frontend's specific needs. This is what GraphQL solves, but you don't need GraphQL — a Spring Boot service that calls 3 microservices and returns one response works fine.

The frontend architect's role: identify when the frontend is doing the API's job. If your component is calling 5 endpoints and merging the results, that's API design feedback for the backend team.

#### GraphQL tradeoffs

GraphQL solves real problems:
- Over-fetching (REST returns the whole resource; GraphQL lets the client pick)
- Under-fetching (REST often requires multiple calls; GraphQL aggregates)
- Schema as contract (typed, introspectable, code-generatable)

GraphQL costs:
- Server-side complexity (N+1 problems, dataloader patterns, auth at field level)
- Client-side caching is harder (Apollo / Relay have learning curves)
- Tooling overhead

GraphQL is a good fit when: you have many client types (web, mobile, partners) consuming the same data with different needs, or when over/under-fetching is genuinely painful. It's overkill for an app where 2 teams ship 1 frontend against 1 backend.

#### The BFF pattern

A BFF is a backend whose only consumer is your specific frontend. It exists to:
- Aggregate multiple microservice calls into one
- Reshape data for the frontend's view models
- Handle auth, session, and CSRF concerns
- Cache aggressively

Why the BFF? Because shaping the response for the frontend belongs to *something* — and putting it in the React app means a slow, JS-heavy app. Putting it in shared microservices means coupling internal services to UI concerns.

If you're at a company with microservices, advocate for a BFF. It's where most of your "we need a faster UI" problems get solved.

---

## Phase 2 — Performance & Quality Engineering

> Architects don't just make things work — they make things work well. This phase builds the skills that separate "it runs" from "it scales."

### 6. Rendering Performance

**Note:** This is summarized here. See `react-performance.md` in this repo for the full deep dive (re-renders, memoization mechanics, profiling).

The architect-level summary:

- **Re-renders aren't the enemy.** They're the unit of work. The question is whether a re-render is *slow*, not whether it happens.
- **Default to measuring.** React DevTools Profiler first, Chrome Performance tab second. Optimize what's actually slow, not what feels suspect.
- **Structural fixes beat memoization.** Moving state down (colocation) and passing children through composition eliminate re-renders without any memo overhead.
- **`React.memo` / `useMemo` / `useCallback`** help only when (a) the work being skipped is real, (b) the props/deps are actually stable, and (c) the equality check is cheaper than the work. All three must be true.
- **Virtualize lists over ~200 items** with non-trivial item components. The DOM cost grows linearly with mounted nodes regardless of memo.
- **Code-split routes** as the first move on bundle size. Almost always the biggest single win.
- **`useTransition` and `useDeferredValue`** for low-priority updates that shouldn't block input.
- **`useSyncExternalStore`** for external state subscriptions, to avoid tearing in concurrent mode.

#### SSR vs CSR vs SSG — the three rendering strategies

The architectural decision that's bigger than React itself.

**Client-Side Rendering (CSR).** Default for create-react-app. HTML is essentially empty; JS bundle loads, executes, then renders. Slow first paint, fast subsequent navigation, simplest hosting (any static host).

**Server-Side Rendering (SSR).** HTML rendered on the server per request, then hydrated by client JS. Fast first paint, dynamic content, SEO-friendly. Requires a Node (or compatible) server, more complex to operate.

**Static Site Generation (SSG).** HTML rendered at build time. Fastest possible first paint, can be cached at the edge. Requires content that doesn't change per-request — marketing sites, docs, blogs.

**Hybrid (Next.js, Remix, etc.)** — mix strategies per route. Marketing pages SSG, dashboard pages SSR, deeply interactive pages CSR after hydration. This is the default for most modern apps.

The architect's question: *"What's the rendering strategy per route, and why?"* If you can't answer that, your app is using whatever the default was.

#### Bundle budget thinking

Set a budget per route: "this route's initial JS must be under N KB gzipped." 200KB is a reasonable starting point for most apps.

Enforce with a tool (`size-limit`, `webpack-bundle-analyzer`, Lighthouse CI). When a PR busts the budget, you have a conversation before merging.

Without a budget, bundles grow monotonically. Every dependency feels small in isolation. They compound.

### 7. Testing Strategy

The architect's job here: **decide what to test, at what level, and why.**

#### The testing trophy (not pyramid)

Kent C. Dodds proposed the "testing trophy" as a modern replacement for the testing pyramid:

```
       /\
      /E2E\         (few — slow, brittle, expensive)
     /------\
    / Integ. \      (most — high-confidence, decent speed)
   /----------\
  /   Unit     \    (many — fast, but limited confidence)
 /--------------\
/    Static      \  (free — types, lint)
------------------
```

The trophy emphasizes that **integration tests have the best confidence-per-effort ratio** for most apps. They exercise multiple units together, mocked only at the network boundary, in a real browser-like environment (jsdom).

This is a shift from the pyramid model, which assumes lots of unit tests at the base. Modern thinking: unit tests are great for pure functions but produce false confidence for code that interacts with React, the DOM, or the network. Integration tests catch the bugs that actually ship.

#### What to test at each level

**Static (free):**
- TypeScript catches type errors
- ESLint catches code-quality issues
- Don't skip these. They're zero-cost compared to writing tests.

**Unit:**
- Pure functions: utilities, reducers, selectors, validators
- Custom hooks with `renderHook`
- Anything where the inputs and outputs are deterministic

**Integration:**
- Components rendered with their real dependencies (except network)
- Multi-component flows (open modal, fill form, submit)
- This is the bulk of your tests in a healthy codebase

**E2E:**
- Critical user flows that span multiple pages (signup → onboarding → first action)
- Smoke tests for "the app loads and the main page works"
- Anything that involves real browser APIs you can't reliably mock (file uploads, geolocation, push notifications)
- A few, slow, valuable

#### React Testing Library philosophy

**Test what the user sees and does, not implementation details.**

Query by accessible role, label, text — not by class names or `data-testid` (unless nothing else works).

```js
// Bad — couples to DOM structure
expect(container.querySelector('.submit-button')).toBeDisabled();

// Good — queries the way assistive tech does
expect(screen.getByRole('button', { name: /submit/i })).toBeDisabled();
```

This forces tests to mirror real usage. Side effect: better accessibility.

Use `userEvent` over `fireEvent` — it simulates full interaction sequences (mousedown, mouseup, focus, click) rather than synthetic single events.

#### MSW for API mocking

Mock Service Worker intercepts requests at the network layer. Tests run against real-looking HTTP responses without hitting the actual network.

```js
// Define handlers once, reuse across unit/integration/E2E/Storybook
export const handlers = [
  http.get('/api/orders', () => HttpResponse.json([{ id: 1, total: 100 }])),
  http.post('/api/orders', () => HttpResponse.json({ id: 2 })),
];
```

No `jest.mock('axios')` per test. Same handlers work across tools. Realistic — your code goes through the same network layer as in production.

#### Tests that survive refactors

The architectural principle: **test behavior, not implementation.**

Bad test (couples to implementation):
```js
expect(component.state.isLoading).toBe(true);
expect(setLoading).toHaveBeenCalled();
```

Good test (couples to behavior):
```js
expect(screen.getByText(/loading/i)).toBeVisible();
```

If you refactor from `useState` to `useReducer`, the bad test breaks even though the behavior is identical. The good test still passes.

Apply this everywhere: assert on what users perceive (text, roles, visibility), not on internal state shape or function-call counts.

### 8. Error Handling & Resilience

The architect's job: design how the app fails. Not just whether features work — how they fail when something goes wrong.

#### Error boundaries

React's mechanism for catching errors in the render tree. A class component implements `componentDidCatch` to catch errors in its children's render, lifecycle, or constructor methods.

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError(error) { return { hasError: true }; }
  componentDidCatch(error, info) { logError(error, info); }
  render() {
    if (this.state.hasError) return <Fallback />;
    return this.props.children;
  }
}
```

**Architectural thinking:** where do you put boundaries?

- **App-level boundary** — catches everything. Renders a generic "something went wrong" page. Last line of defense.
- **Route-level boundaries** — let one route fail without crashing the app. The user can navigate to other routes.
- **Feature-level boundaries** — let one widget fail (e.g., chart fails to render) without breaking the surrounding page.
- **List-item boundaries** — let one row fail without breaking the entire list.

Each boundary level offers a different recovery experience. Don't just have one app-level boundary; layer them.

#### Error boundaries don't catch everything

Notable gaps:
- Event handlers (use try/catch)
- Async code (effects, promises — use try/catch and update error state)
- Server-side rendering errors (different mechanism)
- Errors thrown in the error boundary itself

For event handlers and async, you have to handle errors manually. Many apps wrap these in custom hooks that report to error boundaries or trigger toast notifications.

#### Retry strategies

The architectural question: when an operation fails, what does the user experience?

**Patterns:**
- **Silent retry with backoff.** Retry transparently (1s, 2s, 4s). User never knows. Good for idempotent reads.
- **Retry with user prompt.** "Failed to load. Try again?" — user clicks, retry happens. Good for explicit actions.
- **Optimistic UI with rollback.** Show success immediately, retry in background. If it fails, undo and notify. Best for high-confidence operations.
- **Manual retry only.** Show error, no automatic retry. Good for destructive actions (delete, payment).

The choice depends on:
- Is the operation safe to retry? (idempotent reads vs duplicate writes)
- How important is immediate feedback? (clicking a button vs background fetch)
- What's the cost of a wrong retry? (extra DB read vs duplicate charge)

React Query handles most of this for server data. Define defaults at the QueryClient level and override per-query when needed.

#### Graceful degradation

Architect-level thinking: design so that **failure of one piece doesn't cascade to others.**

- Chart fails to load → show "Unable to load chart, [retry]" — rest of page works
- One API in a parallel fetch fails → show partial data with a notice
- Push notifications service down → app still works, just no push
- WebSocket disconnected → fall back to polling

The opposite is "all-or-nothing" UX where one failure breaks the page. Avoid this by:
1. Identifying the critical path (must work) vs non-critical (nice to have)
2. Wrapping non-critical features in error boundaries
3. Using `Promise.allSettled` instead of `Promise.all` when partial failure is acceptable

#### Offline-first patterns

Increasingly important for mobile-heavy apps.

- **Optimistic updates** — write to local state first, sync to server when online
- **Background sync** — Service Worker queues writes when offline, replays when back online
- **Local-first databases** — RxDB, PouchDB, watermelonDB. Local source of truth, eventually consistent with server
- **Stale data is OK** — show cached data with a "last updated" indicator rather than blocking on a network call

Not every app needs this. Consumer apps with critical mobile usage do. B2B SaaS with reliable network — usually overkill.

#### Logging, monitoring, observability

The architect's responsibility: **know when things break in production before users tell you.**

Three layers:

1. **Error tracking** — Sentry, Bugsnag, Rollbar. Captures uncaught exceptions, attaches stack traces and user context.
2. **Real User Monitoring (RUM)** — measures actual user experience: page load, INP, errors, navigation. Tools: SpeedCurve, New Relic Browser, Datadog RUM.
3. **Application logs** — structured logs from your code for important events (auth failures, payment attempts, key user actions). Goes to log aggregators (Splunk, Datadog Logs, Loki).

Set up alerts on error rate spikes, P95 latency increases, conversion funnel drops. Without alerts, observability is just data; with alerts, it's a safety net.

---

## Phase 3 — System Design & Tech Decisions

> This is where it clicks. You'll practice the actual skill of "someone gives me requirements, I design the system."

### 9. The Frontend System Design Method

A repeatable framework for any "design X from scratch" prompt. Use this in interviews, design reviews, and your own projects.

#### The seven-step framework

For any system, work through these in order:

**1. Requirements clarification**
- What problem does this solve?
- Who are the users? How many?
- What are the key user journeys?
- What are the non-functional requirements? (performance, accessibility, mobile, internationalization, offline)
- What are the constraints? (timeline, team size, existing systems, budget)

This step is the most skipped and the most important. Most "bad designs" are good designs for the wrong problem.

**2. Data model**
- What entities does this system manage?
- What are the relationships?
- What's the shape of each entity?
- What's the source of truth for each piece of data?

Example for a chat app: `User`, `Conversation`, `Message`, `Reaction`. Relationships: User ↔ Conversation is many-to-many; Conversation → Message is one-to-many.

The data model dictates everything downstream — APIs, components, state.

**3. Component tree**
- Sketch the rough UI
- Identify the major components
- Identify the boundaries (which components own which data?)
- Identify shared primitives

Don't draw the perfect tree on attempt 1. Sketch the obvious one, then look for refactor opportunities (lifting state, splitting concerns, finding compound patterns).

**4. State plan**
- Classify each piece of state (local UI / shared UI / URL / server / global)
- Decide where each lives
- For server state, decide caching strategy

This is where your state architecture chops show. A well-classified state plan is one of the strongest signals in design interviews.

**5. API contracts**
- What endpoints does this need?
- For each: method, path, request shape, response shape, error cases
- Real-time? (WebSocket, SSE, polling — and why)
- Auth model?

Even when you don't build the backend, articulate what you'd need from it. This is the negotiation lever.

**6. Performance budget**
- Initial bundle size target
- First contentful paint target
- INP / interaction latency target
- For specific features: how many items max? How often does X update?

Performance budgets force tradeoffs into the open. "We can support 10,000 items" is a constraint that drives virtualization. "We need <100ms input latency" is a constraint that drives transitions or web workers.

**7. Tech stack**
- Frontend framework (default: React unless reason otherwise)
- State management (per the state plan)
- Routing
- Build tool (Vite for new, Webpack for existing/complex)
- Testing (RTL + Vitest/Jest + MSW + Playwright)
- Deployment target

Don't make tech stack the first decision. It's the *consequence* of requirements + data model + state plan, not the starting point.

#### Why this order matters

The trap most engineers fall into is starting from tech stack ("we'll use Next.js + Redux + tRPC") before clarifying requirements. The right order is: *requirements drive data model, which drives components and state, which drives APIs and performance, which drives tech stack.*

Reversing the order is how you end up with a Next.js + tRPC + Redis app for a static marketing site.

#### Practicing the method

The skill is built through repetition. Real prompts to practice on:

- Design a Google Docs-like collaborative editor
- Design Twitter's home feed
- Design an Excel-like spreadsheet
- Design a video conferencing UI
- Design a Slack-like chat
- Design a Notion-like database
- Design an Airbnb listing search
- Design a Figma-like canvas

For each: spend 45 minutes working through the 7 steps. Don't aim for completeness — aim for *coverage* of the framework.

After a few, the framework becomes muscle memory. You'll start applying it unconsciously to your day-to-day work.

### 10. Tech Stack Decisions

The skill of evaluating tools and defending choices.

#### The evaluation framework

For any tool or library, evaluate against four axes:

**1. Fit** — does it solve the actual problem? Most tools solve *adjacent* problems. A tool that solves 90% of the right problem is worse than one that solves 100% of a slightly different problem you've adapted to.

**2. Maturity** — how stable is it? Look at: contributor count, release cadence, issue close rate, age. New tools have rough edges and breaking changes. Old tools may be unmaintained.

**3. Team familiarity** — can your team use it? A theoretically-better tool the team can't wield is a worse choice than a familiar tool. Onboarding cost is real.

**4. Reversibility** — how hard is it to swap out later? Tools deep in your architecture (frameworks, state libraries) are nearly irreversible. Tools at the edges (a date picker, a chart library) are easy to swap.

The bias: prefer reversible decisions when uncertain. Make hard-to-reverse decisions only with high confidence.

#### Build vs buy

For any feature, the recurring question: build it ourselves or use an existing tool?

**Build when:**
- The feature is core to your product (your differentiation)
- Existing tools don't fit your specific needs
- Long-term cost of dependence on the tool exceeds the build cost
- You can't accept the tool's tradeoffs (perf, bundle size, API)

**Buy when:**
- The feature is supporting infrastructure (auth, charts, payments)
- The tool is well-maintained and used at scale by others
- The build cost would be significant
- You'd be reinventing well-solved problems

The classic mistake: building auth in-house. Auth is famously hard, has security implications, and is solved well by Auth0 / Clerk / Cognito. Yet teams build it themselves because "we want full control" or "we'll just use a JWT lib." A year later they're maintaining a complex auth system instead of building product.

The opposite mistake: buying a heavyweight tool for a trivial need. Bringing in Algolia for searching a 200-item list. Use the right size of solution.

#### Migration strategies

When you inherit a system you want to evolve. Three patterns:

**Big bang.** Stop, rewrite, deploy. Highest risk, occasionally the right call for small, well-understood systems.

**Strangler fig.** Build the new system alongside the old. Route new traffic to new, old traffic to old. Gradually migrate, then delete the old. Lowest risk, most common.

**Branch by abstraction.** Wrap the old implementation behind an interface. Build the new implementation behind the same interface. Switch the implementation at runtime via flag. Lets you A/B test, roll back, and migrate gradually.

The architectural lever: most "rewrites" should be strangler figs. Big bangs are tempting but rarely worth the risk.

#### Writing technical RFCs

The RFC (Request For Comments) is the artifact of architecture work. It's how you make decisions visible and defensible.

A good RFC has:

1. **Context** — what's the problem? Why now?
2. **Goals** — what does success look like? What's out of scope?
3. **Proposed solution** — what are you suggesting?
4. **Alternatives considered** — what else did you look at? Why not those?
5. **Tradeoffs** — what does this cost? What are the risks?
6. **Migration plan** — how do we get from current state to proposed state?
7. **Open questions** — what's still uncertain?

The most undervalued section is *alternatives considered*. Showing you evaluated 3-4 options and explaining why you chose this one is what distinguishes architecture from preference. Reviewers will trust your decision more when they see the alternatives.

RFCs become artifacts. They live in Confluence or a `docs/` folder. They explain why the system is the way it is. Years later, when someone asks "why did we choose X," the RFC answers them.

#### Stakeholder communication

Architects must influence without direct authority. Skills:

- **Translate technical to business.** "This refactor will reduce production incidents by ~50% and shorten time-to-feature by 2 weeks" beats "we're improving code quality."
- **Quantify when possible.** "This change saves 200ms of P95 load time, worth $X in conversion based on historical data."
- **Acknowledge tradeoffs upfront.** Hiding tradeoffs erodes trust. Surface them. Stakeholders respect honesty over selling.
- **Make decisions reversible when uncertain.** "Let's try this for a quarter and revisit" lowers resistance.

The architect's reputation compounds. Each well-defended decision builds trust for the next.

### 11. Design System Architecture

The art of building the foundation other developers build on.

#### What a design system is

A design system is more than a component library. It's:

- **Design tokens** — colors, typography, spacing, radii, shadows. The vocabulary.
- **Components** — UI primitives built from tokens. Buttons, inputs, modals.
- **Patterns** — composed examples. "How to build a form." "How to build a settings page."
- **Guidelines** — when to use what. Accessibility rules. Tone of voice.
- **Tooling** — Storybook, Figma libraries, code-gen, lint rules.

Each layer serves a different audience: tokens serve designers and themers, components serve product devs, patterns serve newcomers, guidelines serve the whole org.

#### Tokens — the vocabulary

Tokens are the atomic units of design decisions.

```ts
// Primitive tokens
const colors = {
  blue50: '#E6F1FB',
  blue500: '#378ADD',
  blue900: '#042C53',
  // ...
};

// Semantic tokens (reference primitives)
const semantic = {
  colorTextPrimary: colors.blue900,
  colorBackgroundAccent: colors.blue500,
  // ...
};

// Component tokens (reference semantic)
const button = {
  buttonPrimaryBg: semantic.colorBackgroundAccent,
  buttonPrimaryText: '#fff',
};
```

Three layers (primitive → semantic → component) lets you theme without breaking component contracts. The dark theme just remaps semantic tokens; components don't change.

Token storage: usually CSS variables (so themes can switch at runtime) or compile-time constants (for static optimization). Style Dictionary or Theo can transform a JSON source into all formats.

#### Component API design

The hardest skill in design system work. A component API outlives the component itself — it propagates across hundreds of usages and is expensive to change.

Principles:

**1. Composition over configuration.** Already covered — let consumers compose children rather than enumerate props.

**2. Sensible defaults.** Most usages should require minimal props. `<Button>Save</Button>` should work. Variants are opt-in.

**3. Explicit naming.** `<Button variant="primary">` is better than `<Button primary>` (booleans don't scale — once you have 4 variants, you can't have all 4 booleans true).

**4. Constrained customization.** Don't expose every CSS property. Expose tokens via props (`tone="danger"`, `size="lg"`). Resist `style={{}}` overrides — they break encapsulation.

**5. Polymorphic when needed.** `<Button as="a" href="...">` should produce a link styled like a button. The `as` prop pattern handles this.

**6. Forward refs.** All interactive components should forward refs so consumers can attach them to native elements.

**7. Accessibility built in.** ARIA roles, keyboard handling, focus management — these should work out of the box. If consumers have to add them, they won't.

The wrong API is worse than no component. Every consumer pays the cost of working around it.

#### Headless component architecture

The pattern that's eaten the design system world. Headless libraries (Radix, Reach, Headless UI, Ariakit) provide behavior without styling. Consumers add their own styling.

Why headless wins:
- Styling is the most opinionated part — every team wants different
- Behavior (a11y, focus, keyboard) is universal — solving it once is high leverage
- Composability — headless primitives compose into your custom styled components

Your design system becomes: **headless behavior + your tokens + your styling**. This is faster to build, easier to maintain, more accessible.

For most companies, build on top of Radix or Ariakit. Don't reinvent dropdown menus or dialogs from scratch.

#### Versioning and publishing

The architectural decisions:

**1. Versioning strategy.** Semver: major (breaking), minor (additive), patch (fixes). Be strict — breaking changes that ship as minors break trust.

**2. Distribution.** npm package, monorepo workspace, or git submodule. For a single org, monorepo workspace is usually right. For multiple orgs or open source, npm.

**3. Changelogs.** Auto-generate from commit messages (changesets, semantic-release). Hand-written changelogs go stale.

**4. Migration tools.** For breaking changes, ship codemods (jscodeshift) so consumers can auto-migrate. Even simple codemods (rename `<Button primary>` to `<Button variant="primary">`) dramatically reduce migration cost.

**5. Deprecation strategy.** Mark old APIs as deprecated 1-2 versions before removing. Log warnings in dev. Give consumers time.

The design system's reputation is built on stability. Breaking changes that surprise consumers erode trust fast. Be conservative.

---

## Phase 4 — Build to Prove It

> Theory without practice is just trivia. You'll architect and build a non-trivial app from zero — making every decision yourself, defending each choice.

### 12. The Full-Stack Build Project

The capstone. The goal isn't to ship a unicorn — it's to *make every architecture decision yourself* and have artifacts to point at.

#### Project selection criteria

Pick a project that has:

- **Non-trivial state** — multiple concurrent flows, server state, UI state, URL state, ideally real-time
- **Multiple user flows** — not just CRUD; needs to feel like a real product
- **Performance considerations** — large lists, dashboards, real-time updates, mobile
- **Backend non-trivially** — multiple entities, relationships, auth
- **Cross-functional surface** — accessibility, i18n, error handling, observability

Good candidates:
- **Kanban board** (Trello-lite) — drag and drop, real-time, multi-user
- **Expense tracker** with charts and budgets — data viz, filtering, dashboards
- **Job board** — search/filter, role-based auth (employer vs candidate), email notifications
- **Recipe app** with meal planning — complex data model, search, scheduling
- **Personal CRM** — relationships, history, tasks, notes

Bad candidates:
- A todo list (too simple)
- A blog (too static)
- Anything you've already built variants of

#### The required artifacts

For this to be growth, you need *visible artifacts* — not just a working app, but the decision trail that produced it.

**1. Technical design document.** Before any code. Apply the 7-step framework. Get the doc to a state you'd present in a design review.

**2. ADRs (Architecture Decision Records).** Short docs (1-2 pages each) capturing significant decisions. Format:
   - Title
   - Status (proposed, accepted, deprecated)
   - Context
   - Decision
   - Consequences

Examples:
   - ADR-001: Use Vite over Webpack
   - ADR-002: Use Zustand over Redux for client state
   - ADR-003: Use React Query for server state
   - ADR-004: Feature-based folder structure

**3. README.** Beyond "how to run." Include: architecture overview, key decisions, known limitations, deployment.

**4. Storybook.** Document your design system primitives.

**5. Tests.** Static + unit + integration + 1-2 E2E for the critical path.

**6. Performance budget enforcement.** Lighthouse CI or `size-limit` in your CI.

**7. Deployed and accessible.** Deploy to Vercel/Netlify/Render. Real URLs.

#### The build process

Suggested cadence over ~4 weeks:

**Week 1 — Design.**
- Day 1-2: Requirements, data model
- Day 3-4: Component tree, state plan
- Day 5-7: API contracts, performance budget, tech stack, ADRs

End of week 1: a technical design doc you'd publish on Confluence.

**Week 2 — Foundation.**
- Set up project (Vite + TS + React + your chosen libs)
- Set up backend (Spring Boot or Node/Express — your call)
- Auth flow end-to-end
- One feature end-to-end as a vertical slice

End of week 2: a minimal but real app with one feature working end-to-end.

**Week 3 — Features.**
- Build remaining features
- Real-time / WebSocket if applicable
- Performance optimization on the slow parts
- Error boundaries, retries, graceful degradation

End of week 3: feature-complete app.

**Week 4 — Polish and document.**
- Tests
- Storybook
- README and ADRs
- Deploy
- Lighthouse / accessibility audit

End of week 4: portfolio-ready project with all artifacts.

#### What you'll learn that no tutorial teaches

- The shape of decisions when no one tells you what to do
- The cost of getting decisions wrong (and the cheap ones to walk back)
- Where docs and tutorials lie about how hard something is
- Your actual gaps — the things you assumed you knew but didn't
- How long things actually take

This is the difference between "I know about these patterns" and "I've used these patterns to build something real and defended my choices." It's the difference between knowing about architecture and being an architect.

#### Where to put this

- Public GitHub repo (linkable on LinkedIn, resume)
- README with deployed URL prominently linked
- Pin to your GitHub profile
- Mention in your LinkedIn About section under "recent work"
- Tag in conference talk submissions, blog posts, or interview portfolios

The repo is the artifact that survives. A working app, ADRs, a thoughtful README — these are the proof. Resume bullets say "I led X." This repo *shows* you led X.

---

## How to Use This Roadmap

A few notes on actually working through this:

**Don't go in strict order.** The phases are conceptually sequential, but in practice you'll often need Phase 2 patterns (perf, testing) while doing Phase 4 (build). That's fine. Use the phases as a checklist for what you've covered, not a strict path.

**Each topic deserves its own deep dive.** This document is the skeleton. The flesh comes from working through real problems — your own code, design reviews at work, projects you build, design interview prompts.

**Build artifacts as you go.** The CubeJS schema doc, an ADR for a real decision at Intuit, a tech RFC for a cross-team initiative — these are real artifacts that double as roadmap progress.

**The hardest skill is making decisions and writing them down.** Most senior engineers can recognize good architecture when they see it. The architect difference is generating decisions when nothing exists yet and defending them. The only way to build that muscle is to make decisions you have to defend — in design reviews, in RFCs, in your build project.

**This roadmap doesn't have an end.** Even at staff/principal levels, you keep refining these skills. The roadmap gets you to "confident enough to architect a system from scratch." The deeper levels (org-wide patterns, multi-team architecture, technical strategy) come after.

---

## Cross-References to Other Notes in This Repo

This roadmap complements the other deep-dive notes:

- **React deep-dive** (`react-concepts.md`) — internals supporting Phase 1 (component architecture) and Phase 2 (performance)
- **Redux middleware internals** (`redux-middleware-internals.md`) — state management mechanics supporting Phase 1 (state architecture)
- **Webpack concepts** (`webpack-concepts.md`) — build tooling supporting Phase 2 (performance) and Phase 3 (tech stack decisions)
- **React performance** (`react-performance.md`) — the deep dive backing the rendering performance topic

When working through Phase 2's rendering performance, read `react-performance.md`. When deciding state architecture in Phase 1, the Redux deep-dive shows what's under the hood. When choosing build tools in Phase 3, `webpack-concepts.md` plus the bundler comparison gives the framework.

---

## Further Reading

**Foundational:**
- *A Philosophy of Software Design* — John Ousterhout. On information hiding, complexity, and deep modules. The single most important book for architectural thinking.
- *Designing Data-Intensive Applications* — Martin Kleppmann. Backend-leaning but the patterns transfer.
- *The Pragmatic Programmer* — Hunt & Thomas. Timeless.

**Frontend-specific:**
- *Patterns.dev* (Lydia Hallie, Addy Osmani) — modern frontend patterns
- *Frontend at Scale* (newsletter) — Maxi Ferreira
- *Joshua Comeau's blog* — performance, animations, deep React
- *Kent C. Dodds blog* — testing, hooks, application architecture

**Design and decisions:**
- *Thoughtworks Technology Radar* — what's getting adopted, hyped, declining
- *ADR GitHub examples* — search "architecture decision record" for real ADR examples
- *Decisive* (Heath brothers) — making better decisions under uncertainty

**System design:**
- *Frontend Interview Handbook* — frontend system design questions
- *System Design Interview* (Alex Xu, Vol 1 & 2) — backend-leaning but useful patterns
- *High Performance Browser Networking* — Ilya Grigorik
