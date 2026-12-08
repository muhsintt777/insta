# Insta Social

**A React and TypeScript social application built as a pnpm monorepo of independently built microfrontends.**

The application combines a routing and session-aware shell with federated feature remotes and shared workspace packages. Its architecture focuses on explicit runtime composition, typed cross-app contracts, capability-oriented modules, and isolated UI and infrastructure packages.

## Product Scope

- Browse an authenticated feed; create and edit image posts, like posts, and comment.
- Sign up, sign in, restore a session, and view or edit a profile.
- Friends, chat, and notifications are integrated remote applications with placeholder screens; their user workflows are not implemented yet.
- Use shared UI components and cross-cutting toast, loader, and theme capabilities.

## Engineering Highlights

- **Microfrontend composition:** the shell dynamically loads independently built remotes through Vite Module Federation. Each remote exposes a small `mount` API and returns an `unmount` cleanup function; the shell owns route composition and remote loading/error states.
- **Capability-oriented code:** complex areas are split into focused features. The shell separates auth, current-user, and theme concerns; Posts groups feed, profile posts, forms, API services, validation, and types under its posts feature.
- **Typed integration contracts:** `@insta/contracts` centralizes event names and payload types. A typed event bus lets the shell and remotes coordinate navigation, session changes, posts, user updates, and notifications without direct component imports.
- **Shared package boundaries:** `@insta/ui`, `@insta/http`, `@insta/utils`, and `@insta/contracts` keep reusable concerns outside individual apps. The pnpm workspace catalog aligns dependency versions; Module Federation shares declared runtime dependencies as singletons.
- **Application-owned orchestration:** the shell owns browser routes, Redux store composition, session workflows, and HTTP setup. Remote apps own their mounted UI roots and communicate with the host through explicit mount options and events.
- **Resilient API handling:** `@insta/http` provides a credentialed Axios client, injectable session callbacks, and an expired-token interceptor that deduplicates concurrent refresh work and retries a failed request only once.
- **Typed form boundaries:** Zod schemas define input constraints and infer form types, including post image type/size checks; React Hook Form connects validation to the UI.
- **Testable UI and services:** Vitest and Testing Library cover app routes, forms, service behavior, schemas, Redux slices, and reusable UI. Shared test utilities provide isolated Redux and router context.
- **Style isolation:** CSS Modules use app-specific generated class prefixes to reduce cross-remote style collisions.

## Architecture

```mermaid
flowchart TD
    Browser[Browser] --> Shell[Shell host]
    Shell --> Routes[Routes and layouts]
    Shell --> Session[Session and Redux state]
    Shell -->|dynamic Module Federation import| RemoteMounts[Remote mount APIs]
    RemoteMounts --> Auth[Auth]
    RemoteMounts --> Posts[Posts]
    RemoteMounts --> User[User]
    RemoteMounts --> Friends[Friends]
    RemoteMounts --> Chat[Chat]
    RemoteMounts --> Notifications[Notifications]
    Shell --> Contracts[Typed event contracts]
    RemoteMounts --> Contracts
    Shell --> Shared[Shared workspace packages]
    RemoteMounts --> Shared
    Shared --> API[Social app API]
```

### Runtime composition

The shell configures each remote's `remoteEntry.js`, then lazy-loads its exposed `./mount` module when a route needs it. A remote mounts into a host-provided DOM element and returns an `unmount` callback; the host invokes it during cleanup. Remote loading is represented explicitly as loading, ready, or error UI. Module Federation shares declared dependencies as singletons, including React, avoiding separate React runtimes across the host and remotes.

### App and package boundaries

| Area                                              | Responsibility                                                                                            |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `apps/shell`                                      | Host routes/layouts, auth/session lifecycle, app Redux store, remote loading, and shell-level integration |
| `apps/auth`, `apps/posts`, `apps/user`            | Feature remotes for authentication, posts/feed, and profile experiences                                   |
| `apps/friends`, `apps/chat`, `apps/notifications` | Federated placeholder remotes                                                                             |
| `packages/contracts`                              | Shared types for cross-MFE events, payloads, and domain data                                              |
| `packages/http`                                   | Axios client and authentication response handling                                                         |
| `packages/ui`                                     | Reusable controls, icons, loaders, toast UI, and shared styles                                            |
| `packages/utils`                                  | Framework-independent helpers, including the typed event bus                                              |
| `packages/test-utils`                             | Shared render helper for tests needing Redux and router providers                                         |

Within apps, feature entry points expose their supported APIs; for example, shell features export services, selectors, actions, and types through `index.ts`, while Posts keeps its feature implementation together. This is an architectural convention rather than a fully enforced feature-import rule in the current ESLint configuration.

### Cross-MFE communication and state

The shell coordinates browser routing and the authenticated session. Remote roots receive the context they need through typed mount options and exchange cross-app events using event names and payload types from `@insta/contracts`; they do not need direct imports of one another's UI. Redux Toolkit holds shell-owned auth, current-user, and theme state. Short-lived view state, such as the feed's loaded posts and comment modal, remains close to the UI that owns it.

### Session and request lifecycle

At startup, the shell configures the HTTP client before rendering and dispatches session restoration. The workflow refreshes auth, fetches the current user, and updates auth/user state; failure clears the profile and marks the session failed. Requests include credentials. On an expired-token response, the Axios interceptor shares an in-flight refresh promise, retries the original request once, and delegates signed-out handling to shell-provided callbacks. Protected routes are rendered only for authenticated sessions.

### Implementation examples

| Engineering concern                             | Code reference                                                                                      |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Host/remote configuration and singleton sharing | [`vite.config.ts`](apps/shell/vite.config.ts)                                                       |
| Dynamic remote mounting and cleanup             | [`feed.tsx`](apps/shell/src/remotes/feed.tsx), [`mount.tsx`](apps/posts/src/mount.tsx)              |
| Typed cross-app event payloads                  | [`index.ts`](packages/contracts/src/index.ts), [`event-bus.ts`](packages/utils/src/event-bus.ts)    |
| Session orchestration                           | [`session-workflows.ts`](apps/shell/src/app/session-workflows.ts)                                   |
| HTTP adapter and refresh/retry boundary         | [`configure-http.ts`](apps/shell/src/app/configure-http.ts), [`http.ts`](packages/http/src/http.ts) |
| Schema-derived form types                       | [`post-validation.ts`](apps/posts/src/features/posts/forms/post-validation.ts)                      |
| Reusable test providers                         | [`render.tsx`](packages/test-utils/src/test/render.tsx)                                             |

## Stack

- React 18, TypeScript 5 (strict mode), and Vite 7
- Vite Module Federation
- Redux Toolkit and React Redux
- React Router 6
- Axios
- Material UI with Emotion
- React Hook Form, Zod, and `@hookform/resolvers`
- CSS Modules
- Vitest, jsdom, and React Testing Library

## Getting Started

### Prerequisites

- Node.js 22 or newer
- pnpm 12.3.4 (`corepack enable` and the `packageManager` field select the workspace version)

### Install and run

```bash
pnpm install
pnpm dev
```

This starts the shell at `http://localhost:5173` and the remotes on ports `5174`–`5179`. Local remote and API URLs are listed in `apps/shell/.env.sample`; the Auth app has its API URL in `apps/auth/.env.sample`. Run `pnpm stop` to stop the development servers.

## Routes

| Route            | Access    | Screen                      |
| ---------------- | --------- | --------------------------- |
| `/`              | Protected | Home feed                   |
| `/friends`       | Protected | Friends (placeholder)       |
| `/chat`          | Protected | Chat (placeholder)          |
| `/notifications` | Protected | Notifications (placeholder) |
| `/profile`       | Protected | Profile                     |
| `/auth/login`    | Public    | Login                       |
| `/auth/signup`   | Public    | Sign up                     |

## API Configuration

The API base URL is read from the `VITE_API_URL` Vite environment variable. Local defaults are `http://localhost:4000/api` in `apps/shell/.env.sample` and `apps/auth/.env.sample`; copy the relevant sample to a local `.env` file and adjust it for your backend.

The Axios client uses `withCredentials: true`, so a cross-origin API must allow credentialed requests from the app origin and configure cookie attributes appropriately. Authentication refresh and protected-route behavior depend on the API's auth endpoints and error types.
