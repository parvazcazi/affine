# AFFiNE — Complete Reverse Engineering Report

## Context

This document is a comprehensive reverse engineering of the [AFFiNE](https://github.com/toeverything/AFFiNE) repository. AFFiNE is an open-source, local-first, collaborative workspace that combines documents, whiteboards, and databases — positioned as an open alternative to Notion + Miro. The goal is to deeply understand how the app is built, why it is structured this way, and how to rebuild its ideas independently.

**Evidence basis:** Every claim below is grounded in files actually inspected. File paths are cited throughout. Uncertainty is flagged explicitly.

---

# PHASE 1 — REPOSITORY RECONNAISSANCE

## A. Repo Identity

| Property | Value |
|----------|-------|
| **What** | Collaborative knowledge workspace (docs + whiteboard + database) |
| **Problem** | Unified writing, drawing, and planning with privacy and local-first sync |
| **Platforms** | Web, Desktop (Electron), iOS, Android (Capacitor) |
| **Architecture** | Local-first, CRDT-based, cloud-optional, AI-enhanced |
| **Languages** | TypeScript (primary), Rust (native perf modules) |
| **Frameworks** | React 18, NestJS, BlockSuite (custom editor), Yjs/y-octo (CRDT) |
| **Package manager** | Yarn 4.12.0 (Berry) with workspaces |
| **Monorepo** | Yes — Yarn workspaces spanning `packages/`, `blocksuite/`, `tools/`, `tests/` |
| **Version** | 0.26.3 |
| **License** | MIT (Community Edition) |

**Source:** `package.json:1-20`, `README.md`, `Cargo.toml`

## B. Top-Level Map

```
affine/
├── blocksuite/          # Custom block-based editor framework (Lit + Yjs)
│   ├── affine/          #   AFFiNE-specific blocks (20+ block types)
│   ├── framework/       #   Core: store, std, global, sync
│   └── playground/      #   Demo/test harness
├── packages/
│   ├── frontend/        # Client applications
│   │   ├── apps/        #   web, electron, electron-renderer, ios, android, mobile
│   │   ├── core/        #   Main app logic (~65 feature modules)
│   │   ├── component/   #   UI component library (37 components)
│   │   ├── native/      #   Rust NAPI bindings (SQLite, media capture)
│   │   ├── routes/      #   Route definitions
│   │   ├── i18n/        #   Internationalization
│   │   ├── track/       #   Telemetry
│   │   └── templates/   #   Document templates
│   ├── backend/
│   │   ├── server/      #   NestJS GraphQL + WebSocket server
│   │   └── native/      #   Rust NAPI (image processing, PDF, tiktoken)
│   └── common/
│       ├── infra/       #   Custom DI framework (@toeverything/infra)
│       ├── nbstore/     #   Storage abstraction (IDB, SQLite, Cloud)
│       ├── y-octo/      #   Rust CRDT implementation (Yjs-compatible)
│       ├── graphql/     #   Auto-generated GraphQL types
│       ├── theme/       #   Design tokens
│       └── env/, debug/, error/, reader/, s3-compat/
├── tools/               # CLI, commitlint, changelog, utilities
├── tests/               # E2E: affine-cloud, desktop, mobile, blocksuite
├── .docker/             # Docker configs (dev + selfhost)
└── docs/                # Build guides, contributing docs
```

## C. Build & Tooling Map

| Concern | Tool | Config File |
|---------|------|-------------|
| Build system | Vite + custom `@affine-tools/cli` (esbuild) | `tools/cli/` |
| Package manager | Yarn 4.12.0 (Berry, hardlinks-local) | `.yarnrc.yml` |
| Linting | ESLint 9 + Oxlint 1.47 | `eslint.config.mjs`, `.oxlintrc.json` |
| Formatting | Prettier 3.7.4 | `.prettierrc` |
| Type checking | TypeScript 5.9.3 (strict, composite projects) | `tsconfig.json` (160+ references) |
| Unit testing | Vitest | `vitest.config.ts` |
| E2E testing | Playwright | `tests/` |
| CI/CD | GitHub Actions (12 workflows) | `.github/workflows/` |
| Rust toolchain | Rust 1.93.1, NAPI 3.7 | `rust-toolchain.toml`, `Cargo.toml` |
| Containerization | Docker Compose (selfhost: PostgreSQL + Redis) | `.docker/selfhost/compose.yml` |
| Code generation | GraphQL Code Generator, Prisma | `packages/common/graphql/` |
| Coverage | Istanbul via Vitest | `codecov.yml`, `nyc.config.js` |
| Git hooks | Husky (pre-commit) | `.husky/` |
| Commit linting | Custom commitlint | `tools/commitlint/` |
| Dependency updates | Renovate | `renovate.json` |

## D. First-Pass Architecture

```mermaid
graph TB
    subgraph "Client Platforms"
        WEB[Web App<br/>React + Vite]
        ELECTRON[Desktop App<br/>Electron 39]
        MOBILE[Mobile Apps<br/>Capacitor iOS/Android]
    end

    subgraph "Frontend Core"
        DI[DI Framework<br/>@toeverything/infra]
        MODULES[65 Feature Modules]
        EDITOR[BlockSuite Editor<br/>Lit Web Components]
        NBSTORE_CLIENT[nbstore Client<br/>SharedWorker]
    end

    subgraph "Storage Layer"
        IDB[(IndexedDB)]
        SQLITE[(SQLite<br/>Electron)]
        CLOUD_SYNC[Cloud Sync<br/>Socket.IO]
    end

    subgraph "Backend"
        NESTJS[NestJS Server<br/>GraphQL + REST]
        SYNC_GW[Sync Gateway<br/>WebSocket]
        COPILOT[Copilot Plugin<br/>Multi-LLM AI]
        PAYMENT[Payment<br/>Stripe]
    end

    subgraph "Data"
        PG[(PostgreSQL<br/>+ pgvector)]
        REDIS[(Redis)]
        R2[Cloudflare R2<br/>Blob Storage]
    end

    WEB --> DI
    ELECTRON --> DI
    MOBILE --> DI
    DI --> MODULES
    MODULES --> EDITOR
    MODULES --> NBSTORE_CLIENT
    NBSTORE_CLIENT --> IDB
    NBSTORE_CLIENT --> SQLITE
    NBSTORE_CLIENT --> CLOUD_SYNC
    CLOUD_SYNC --> SYNC_GW
    NESTJS --> PG
    NESTJS --> REDIS
    NESTJS --> R2
    SYNC_GW --> PG
    COPILOT --> PG
```

## Files to Read First (Shortest Path to Understanding)

1. `packages/frontend/apps/web/src/app.tsx` — How the app boots and DI wires up
2. `packages/common/infra/src/framework/core/framework.ts` — The DI container
3. `packages/frontend/core/src/modules/index.ts` — All 65 feature modules registered
4. `packages/frontend/core/src/desktop/router.tsx` — All routes
5. `packages/backend/server/src/app.module.ts` — Backend module composition
6. `packages/backend/server/schema.prisma` — Complete data model
7. `packages/common/nbstore/src/storage/doc.ts` — Storage abstraction interface
8. `packages/backend/server/src/core/sync/gateway.ts` — Real-time sync protocol
9. `blocksuite/framework/store/src/` — Editor CRDT store
10. `packages/backend/server/src/plugins/copilot/` — AI system

---

# PHASE 2 — EXECUTION TRACE

## 1. How the App Boots

**Entry point:** `packages/frontend/apps/web/src/index.tsx` → `createRoot().render(<App />)`

**Boot sequence** (from `packages/frontend/apps/web/src/app.tsx`):

```
1. Create SharedWorker for nbstore (document storage)
   → new SharedWorker(workerUrl, 'affine-shared-worker')
   → StoreManagerClient wraps worker with OpClient RPC

2. Create Framework (DI container)
   → new Framework()

3. Register all modules
   → configureCommonModules(framework)      // 65 modules
   → configureBrowserWorkbenchModule()       // browser-specific workbench
   → configureLocalStorageStateStorageImpls() // localStorage persistence
   → configureBrowserWorkspaceFlavours()     // workspace types

4. Wire platform-specific implementations
   → framework.impl(NbstoreProvider, { openStore: storeManagerClient.open })
   → framework.impl(PopupWindowProvider, { open: window.open })

5. Create provider (resolve DI graph)
   → const frameworkProvider = framework.provider()

6. Start lifecycle
   → LifecycleService.applicationStart()

7. Render React tree
   <Suspense>
     <FrameworkRoot framework={frameworkProvider}>
       <CacheProvider value={emotionCache}>
         <I18nProvider>
           <AffineContext store={jotaiStore}>
             <RouterProvider router={router} />
           </AffineContext>
         </I18nProvider>
       </CacheProvider>
     </FrameworkRoot>
   </Suspense>
```

**Provider hierarchy:** FrameworkRoot → CacheProvider (Emotion) → I18nProvider → AffineContext (Jotai) → RouterProvider (React Router)

## 2. Representative User Action Traces

### Action 1: User types text in a document

```
1. Keystroke in BlockSuite editor (Lit web component)
2. BlockSuite updates Yjs Y.Doc (binary CRDT update emitted)
3. ydoc.on('update') fires → Uint8Array update generated
4. DocFrontend.pushDocUpdate({ docId, bin: update, editor: userId })
5. LOCAL: IndexedDB updates table ← INSERT (docId, bin, createdAt)
6. LOCAL: BroadcastChannel.postMessage() → other tabs notified
7. SYNC: CloudDocStorage → socket.emit('space:push-doc-update', base64(update))
8. SERVER: SyncGateway receives → DocStorageAdapter.pushDocUpdates()
9. SERVER: INSERT into updates table (PostgreSQL)
10. SERVER: Emit 'doc.updates.pushed' event
11. SERVER: SyncGateway broadcasts 'space:broadcast-doc-updates' to room
12. OTHER CLIENTS: Receive broadcast → base64 decode → applyUpdate(ydoc, bin)
13. OTHER CLIENTS: Editor re-renders with new content
```

### Action 2: User uploads an image

```
1. User drags image into editor
2. BlockSuite creates affine:image block
3. BlobStorage.set({ key: blobKey, data: Uint8Array, mime: 'image/png' })
4. LOCAL: IndexedDB blobData ← INSERT binary
5. SYNC: CloudBlobStorage.set() called
6. CLOUD: createBlobUploadMutation → returns upload method
7. CLOUD: If PRESIGNED → PUT directly to Cloudflare R2 signed URL
8. CLOUD: completeBlobUploadMutation → status: 'completed'
9. SERVER: Blob record in PostgreSQL (metadata only)
10. OTHER CLIENTS: BlobSync downloads from cloud on demand
11. RENDER: <img src={objectURL(blob.data)} />
```

### Action 3: User asks AI copilot a question

```
1. User opens AI chat panel, types question
2. Frontend: createCopilotSession mutation (GraphQL)
3. Frontend: createCopilotMessage mutation (stores user message)
4. Frontend: Subscribe to SSE stream at /api/copilot/chat/{sessionId}/stream
5. SERVER: CopilotController.chatStream()
   a. ChatSessionService resolves session + prompt template
   b. CopilotProviderFactory.getProvider() → selects model (GPT-4o, Claude, etc.)
   c. Check user quota (subscription status)
   d. If tools configured: attach tool definitions (doc_read, web_search, etc.)
   e. provider.streamText(messages) → async generator of tokens
6. SERVER: RxJS pipeline: tokens → SSE events → accumulate full response
7. SERVER: Save complete message to AiSessionMessage table
8. FRONTEND: Parse SSE events, display streaming text
9. If tool calls: server executes tools, feeds results back to LLM
```

### Action 4: User creates a new workspace

```
1. User clicks "New Workspace" in sidebar
2. WorkspaceService.createWorkspace()
3. LOCAL: New IndexedDB database created (workspace:{id})
4. LOCAL: Root Y.Doc initialized with workspace metadata
5. If cloud-enabled: GraphQL mutation to create server workspace
6. SERVER: INSERT into workspaces table
7. SERVER: INSERT WorkspaceUserRole (owner)
8. SYNC: WebSocket joins workspace room
9. UI: Router navigates to /workspace/{id}/{rootDocId}
```

## 3. Data Flow Diagrams

### UI State Flow
```mermaid
graph LR
    A[User Action] --> B[React Component]
    B --> C[useService Hook]
    C --> D[Service / Entity]
    D --> E[LiveData Observable]
    E --> F[useLiveData Hook]
    F --> B
    D --> G[Store / Persistence]
    G --> H[(IndexedDB / Cloud)]
```

### Sync Protocol Flow
```mermaid
sequenceDiagram
    participant Editor as BlockSuite Editor
    participant YDoc as Yjs Y.Doc
    participant IDB as IndexedDB
    participant WS as WebSocket
    participant Server as NestJS Server
    participant PG as PostgreSQL
    participant Others as Other Clients

    Editor->>YDoc: User edits content
    YDoc->>IDB: pushDocUpdate(binary)
    YDoc->>WS: space:push-doc-update (base64)
    WS->>Server: Receive update
    Server->>PG: INSERT into updates
    Server->>Server: Emit doc.updates.pushed
    Server->>Others: space:broadcast-doc-updates
    Others->>Others: applyUpdate(ydoc, binary)
    Others->>IDB: Persist to local IndexedDB
```

---

# PHASE 3 — FEATURE INVENTORY

## Core Product Features

| Feature | Behavior | Key Files | Maturity |
|---------|----------|-----------|----------|
| **Block-based Document Editor** | Rich text with 20+ block types (paragraph, list, code, callout, LaTeX, divider) | `blocksuite/affine/blocks/` | Mature |
| **Edgeless Whiteboard** | Infinite canvas with shapes, connectors, mind maps, frames | `blocksuite/affine/gfx/`, `blocks/surface-*` | Mature |
| **Database/Table View** | Structured data with views (table, kanban, list) | `blocksuite/affine/data-view/` | Mature |
| **Document Collections** | Organize docs into collections with filters | `packages/frontend/core/src/modules/collection/` | Mature |
| **Tags** | Tag documents for organization | `modules/tag/` | Mature |
| **Favorites** | Pin documents for quick access | `modules/favorite/` | Mature |
| **Journal** | Daily notes feature | `modules/journal/` | Mature |
| **Quick Search / Command Palette** | ⌘K search across docs, commands, tags | `modules/quicksearch/` | Mature |
| **Document Sharing** | Public doc links with permissions | `modules/share-doc/`, `modules/share-setting/` | Mature |
| **Comments** | Inline comments with threads | `modules/comment/` | Mature |
| **PDF Viewer** | Native PDF rendering | `modules/pdf/` | Mature |
| **Templates** | Document templates library | `modules/template-doc/`, `modules/import-template/` | Mature |
| **Trash / Recovery** | Soft delete with restore | Workspace module | Mature |
| **Doc Links / Backlinks** | Bidirectional document linking | `modules/doc-link/` | Mature |

## Platform / Infrastructure Features

| Feature | Key Files | Maturity |
|---------|-----------|----------|
| **Local-First Sync** | `packages/common/nbstore/` | Mature |
| **Real-Time Collaboration** | `packages/backend/server/src/core/sync/` | Mature |
| **Offline Support** | IndexedDB + BroadcastChannel | Mature |
| **Cross-Tab Sync** | BroadcastChannel in nbstore | Mature |
| **Multi-Platform** | Electron, Capacitor, Web | Mature |
| **Self-Hosting** | `.docker/selfhost/` | Mature |
| **Workspace Permissions** | RBAC: Owner/Admin/Collaborator/External | Mature |
| **Document-Level Permissions** | Reader/Editor/Manager per doc | Mature |

## AI / LLM Features

| Feature | Key Files | Maturity |
|---------|-----------|----------|
| **AI Chat** | `plugins/copilot/` | Mature |
| **Multi-Provider LLM** | OpenAI, Anthropic, Google, Perplexity, FAL, Morph | Mature |
| **Tool Calling** | 14 tools: doc_read, doc_edit, web_search, etc. | Mature |
| **RAG / Semantic Search** | pgvector embeddings (1024-dim) | Mature |
| **Workflow Orchestration** | Presentation, brainstorm, image-filter graphs | Mature |
| **Image Generation** | FAL integration | Mature |
| **Audio Transcription** | AiJobs background processing | Mature |
| **AI Reasoning/Playground** | `modules/ai-button/` | Experimental |
| **Doc Summarization** | `modules/doc-summary/` | Mature |
| **Context Embeddings** | Per-session file/doc context | Mature |

## Collaboration Features

| Feature | Key Files | Maturity |
|---------|-----------|----------|
| **Real-Time Cursors** | Awareness protocol in sync gateway | Mature |
| **Presence Indicators** | `space:update-awareness` messages | Mature |
| **Invite System** | Email + link invitations with status tracking | Mature |
| **Team Workspaces** | Seat management, billing integration | Mature |

## Admin / Internal Features

| Feature | Key Files | Maturity |
|---------|-----------|----------|
| **Admin Panel** | `packages/frontend/admin/` | Partial |
| **Workspace Stats** | `WorkspaceAdminStats` tables | Mature |
| **Queue Dashboard** | BullMQ dashboard module | Mature |
| **License Management** | `InstalledLicense` model | Mature |
| **Doc View Analytics** | `WorkspaceDocViewDaily` table | Mature |

## Growth / Monetization Features

| Feature | Key Files | Maturity |
|---------|-----------|----------|
| **Stripe Payments** | `plugins/payment/` | Mature |
| **Subscription Plans** | Pro, AI, Team plans | Mature |
| **RevenueCat (IAP)** | iOS/Android in-app purchases | Mature |
| **Quota System** | Storage + AI token quotas | Mature |
| **Telemetry** | `modules/telemetry/`, `@affine/track` | Mature |
| **Onboarding** | `/onboarding` route | Mature |
| **Notifications** | In-app + email notifications | Mature |
| **Calendar Integration** | CalDAV + Google Calendar | Experimental |
| **Web Clipper** | `modules/import-clipper/` | Partial |
| **Theme Editor** | `/theme-editor` route | Experimental |

## Hidden / Unfinished

- **MCP Integration** — `plugins/copilot/mcp/` (Model Context Protocol support, early)
- **Media Capture** — `packages/frontend/native/media_capture/` + playground (screen/audio recording)
- **Workspace Indexer Embedding** — `modules/workspace-indexer-embedding/` (client-side embedding)
- **Integration Module** — `modules/integration/` (generic integration framework)
- **Blob Management** — `modules/blob-management/` (UI for managing workspace files)

---

# PHASE 4 — ARCHITECTURAL DECONSTRUCTION

## A. Architectural Style

AFFiNE is a **local-first, CRDT-native, modular monolith** with a custom DI framework.

**Observed architectural patterns:**
- **Local-first architecture** — All writes go to IndexedDB first, sync to cloud async
- **CRDT-based data model** — Yjs binary encoding for all document state
- **Module-per-feature** — 65 discrete feature modules with explicit DI registration
- **Scoped dependency injection** — Custom `Framework` class with hierarchical scopes
- **Event-driven backend** — NestJS with EventBus for decoupled module communication
- **Plugin architecture (backend)** — Core modules vs plugin modules (Copilot, Payment, OAuth)
- **Multi-runtime embedding** — Same core runs in browser, Electron, and Capacitor

**Absent patterns:**
- No microservices (monolithic NestJS server with "flavors" for different deployment modes)
- No Redux/Zustand (custom LiveData + DI instead)
- No REST API (GraphQL + WebSocket only)
- No server-side rendering

## B. Module System & Boundaries

### Frontend DI Framework (`@toeverything/infra`)

**Source:** `packages/common/infra/src/framework/core/framework.ts`

The custom DI framework is the architectural backbone. It provides:

```typescript
class Framework {
  // Registration
  service(ServiceClass, [deps])    // Singleton per scope
  entity(EntityClass, [deps])      // Factory-created, no cache
  store(StoreClass, [deps])        // State containers, cached
  impl(Identifier, Implementation) // Interface binding
  scope(ScopeClass)                // Create nested scope

  // Resolution
  provider(scope?, parent?)        // Create resolver
}
```

**Component hierarchy:**
- `Service` — Singleton-like, shared across scope (e.g., `WorkbenchService`)
- `Entity` — Instance-per-creation with props (e.g., `Editor`, `Doc`)
- `Store` — State containers (e.g., `FeatureFlagStore`)

**Scope system:** Hierarchical scopes for isolation:
- Root scope → `ServerScope` → `WorkspaceScope` → `EditorScope` → `ViewScope`
- Each scope gets its own `FrameworkProvider` that delegates to parent

**Reactive layer:** `LiveData<T>` (extends RxJS `Observable<T>`):
- Synchronous `.value` access
- RxJS operator compatibility
- React integration via `useLiveData()` hook (uses `useSyncExternalStore`)
- Composable: `LiveData.computed(get => get(a$) + get(b$))`

### Backend Module System (NestJS)

**Source:** `packages/backend/server/src/app.module.ts`

The backend uses an `AppModuleBuilder` with conditional module loading:

```typescript
factor
  .use(...FunctionalityModules)           // Always: Prisma, Redis, Cache, Events, Jobs
  .use(UserModule, AuthModule, PermissionModule) // Always: auth
  .useIf(() => env.flavors.graphql, GqlModule, CopilotModule, PaymentModule)
  .useIf(() => env.flavors.sync, SyncModule)
  .useIf(() => env.flavors.doc, DocServiceModule)
  .useIf(() => env.flavors.front, StaticFileModule)
```

**Server flavors** allow deploying different capabilities:
- `graphql` — API server
- `sync` — Real-time sync server
- `doc` — Document processing
- `renderer` — Server-side rendering
- `front` — Static file serving (self-hosted all-in-one)

## C. Data Model & Persistence

### Central Entities (from `schema.prisma`)

```mermaid
erDiagram
    User ||--o{ WorkspaceUserRole : has
    User ||--o{ AiSession : creates
    User ||--o{ ConnectedAccount : authenticates
    User ||--o{ UserSession : sessions

    Workspace ||--o{ WorkspaceUserRole : members
    Workspace ||--o{ WorkspaceDoc : contains
    Workspace ||--o{ Blob : stores
    Workspace ||--o{ Comment : has

    WorkspaceDoc ||--o{ WorkspaceDocUserRole : permissions

    Snapshot {
        string workspaceId PK
        string id PK
        bytes blob
        bigint size
        bytes state
        datetime updatedAt
    }

    Update {
        string workspaceId PK
        string id PK
        datetime createdAt PK
        bytes blob
    }

    Snapshot ||--o{ Update : "merges from"
    Snapshot ||--o{ SnapshotHistory : "versions"
    Snapshot ||--o{ AiWorkspaceEmbedding : "embedded"

    AiSession ||--o{ AiSessionMessage : messages
    AiSession ||--o{ AiContext : contexts
    AiContext ||--o{ AiContextEmbedding : embeddings

    Subscription {
        string targetId
        string plan
        string recurring
        string status
    }
```

### Storage Architecture (Snapshot + Updates Pattern)

The most important architectural decision: **documents are stored as Yjs CRDT binaries**, not JSON.

```
Write path (O(1)):
  1. Append binary update to `updates` table
  2. Return timestamp immediately

Read path (amortized):
  1. Load snapshot (last merged state)
  2. Load all unmerged updates
  3. If updates exist: squash via mergeUpdates(), save new snapshot, delete updates
  4. Return merged result
```

This is a **write-optimized, lazy-squash** pattern that defers expensive CRDT merging to reads.

### Pluggable Storage Backends

**Source:** `packages/common/nbstore/src/storage/`

| Backend | Use Case | Doc Storage | Blob Storage |
|---------|----------|-------------|-------------|
| IndexedDB | Browser | `impls/idb/doc.ts` | `impls/idb/blob.ts` |
| SQLite | Electron | `impls/sqlite/` | File system |
| Cloud | Server sync | `impls/cloud/doc.ts` (Socket.IO) | `impls/cloud/blob.ts` (HTTP/R2) |
| BroadcastChannel | Cross-tab | Tab coordination | N/A |

## D. State Management Strategy

| State Type | Mechanism | Example |
|------------|-----------|---------|
| Component-local | React useState/useRef | Form inputs, UI toggles |
| Feature-scoped | LiveData in Service/Entity | Editor mode, sidebar state |
| Global app state | LiveData in root-scope Services | Auth session, theme, feature flags |
| Server-derived | GraphQL queries + LiveData | Workspace members, subscription status |
| Persisted | IndexedDB/localStorage via GlobalState | User preferences, last workspace |
| Document state | Yjs Y.Doc (CRDT) | All document content |
| Real-time | Awareness protocol | Cursors, presence |

**How chaos is avoided:**
- Scoped DI prevents cross-feature state leakage
- LiveData provides synchronous reads + reactive updates
- Yjs CRDT eliminates merge conflicts
- Each module owns its state via Service/Store pattern

## E. API / Backend Architecture

| Layer | Technology | Location |
|-------|-----------|----------|
| API protocol | GraphQL (primary) | `packages/backend/server/src/schema.gql` |
| Real-time | Socket.IO WebSocket | `src/core/sync/gateway.ts` |
| REST | Express routes (blobs, copilot SSE) | `src/plugins/copilot/controller.ts` |
| Validation | NestJS guards + Prisma types | `src/core/auth/guard.ts` |
| Business logic | NestJS services + models | `src/core/`, `src/plugins/`, `src/models/` |
| Auth | Session cookies + JWT + OAuth | `src/core/auth/` |
| Rate limiting | `CloudThrottlerGuard` | `src/base/throttler/` |

**Backend server boot:** `packages/backend/server/src/server.ts`
```
NestFactory.create(AppModule)
→ CORS, body parsing (100MB), GraphQL uploads
→ AuthGuard + ThrottlerGuard globally applied
→ SocketIoAdapter for WebSocket
→ Listen on configurable port
```

## F. Extensibility Model

**Adding a new feature requires:**
1. Create module folder in `packages/frontend/core/src/modules/{feature}/`
2. Define Service, Entity, and/or Store classes
3. Write `configure{Feature}Module(framework)` function
4. Register in `modules/index.ts` → `configureCommonModules()`
5. If backend needed: create NestJS module in `src/core/` or `src/plugins/`
6. If editor blocks: add block in `blocksuite/affine/blocks/`

**BlockSuite extensibility:**
- Custom block types via `BlockSpec`
- Custom inline elements
- Custom widgets
- Extension loader system (`blocksuite/affine/ext-loader/`)

## G. Performance Strategy

| Technique | Where |
|-----------|-------|
| **Lazy loading** | All routes use `lazy: () => import()` |
| **SharedWorker** | nbstore runs in SharedWorker to share across tabs |
| **Binary protocol** | Base64-encoded Yjs binaries over WebSocket (not JSON) |
| **Update compression** | `mergeUpdatesInApplyWay()` native Rust module |
| **Incremental sync** | State vector diffing — only missing data transferred |
| **Snapshot squashing** | Deferred merge prevents write-path latency |
| **Vanilla Extract** | Zero-runtime CSS-in-JS |
| **Memoization** | React.memo + useMemo throughout components |
| **Virtualization** | Used in lists/tables (inferred from structure) |

## H. Reliability & Safety

| Concern | Approach |
|---------|----------|
| **Error boundaries** | `AffineErrorComponent` wraps routes, Sentry integration |
| **Retry logic** | Socket.IO auto-reconnect, sync peer retry with backoff |
| **Conflict resolution** | CRDT (Yjs) — mathematically conflict-free |
| **Transaction safety** | Prisma `$transaction()`, CLS plugin for request-scoped transactions |
| **Schema safety** | Prisma typed queries, Zod validation for AI tools |
| **Permission enforcement** | `AccessController` at sync gateway, `AuthGuard` globally |
| **AI guardrails** | Quota enforcement, rate limiting, provider error wrapping |
| **Soft deletes** | 30-day recovery window for blobs |

---

# PHASE 5 — AI / LLM / AGENT ANALYSIS

## AI Classification: **Agentic Workflow Assistant with RAG**

This is NOT a simple LLM wrapper. AFFiNE has a production-grade, multi-provider AI system with tool calling, RAG, workflow orchestration, and streaming.

## AI Capability Inventory

| Capability | Implementation |
|------------|---------------|
| Multi-provider LLM | OpenAI, Anthropic (official + Vertex), Google Gemini (official + Vertex), Perplexity, FAL, Morph |
| Streaming completions | SSE endpoints with RxJS, async generators |
| Tool/function calling | 14 tools with Zod schemas |
| RAG / semantic search | pgvector (1024-dim), Gemini embeddings, LLM re-ranking |
| Workflow orchestration | Node-based graph execution (presentation, brainstorm, image-filter) |
| Structured output | `streamObject()` with JSON schema validation |
| Image generation | FAL integration |
| Audio transcription | Background AiJobs with status tracking |
| Prompt management | Database-stored prompts with template variables |
| Context management | Per-session embedding with file/doc context |
| Quota/billing | Per-user token/message tracking, subscription gating |
| MCP integration | Early-stage Model Context Protocol support |

## Key AI Files

| Component | Path |
|-----------|------|
| Module entry | `packages/backend/server/src/plugins/copilot/index.ts` |
| SSE controller | `plugins/copilot/controller.ts` |
| Session management | `plugins/copilot/session.ts` |
| Provider base | `plugins/copilot/providers/provider.ts` |
| Provider factory | `plugins/copilot/providers/factory.ts` |
| OpenAI provider | `plugins/copilot/providers/openai.ts` |
| Anthropic provider | `plugins/copilot/providers/anthropic/official.ts` |
| Tools index | `plugins/copilot/tools/index.ts` |
| Semantic search tool | `plugins/copilot/tools/doc-semantic-search.ts` |
| Embedding client | `plugins/copilot/embedding/client.ts` |
| Workflow service | `plugins/copilot/workflow/service.ts` |
| Prompt definitions | `plugins/copilot/prompt/prompts.ts` |
| Frontend copilot client | `blocksuite/ai/provider/copilot-client.ts` |
| AI button module | `packages/frontend/core/src/modules/ai-button/` |

## AI Chat Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant SSE as SSE Endpoint
    participant Session as ChatSessionService
    participant Factory as ProviderFactory
    participant LLM as LLM Provider
    participant Tools as Tool Executor
    participant PG as PostgreSQL

    User->>Frontend: Type message
    Frontend->>PG: createCopilotMessage (GraphQL)
    Frontend->>SSE: GET /api/copilot/chat/{id}/stream
    SSE->>Session: Get session + resolve model
    Session->>Factory: getProvider(model)
    Factory-->>Session: Provider instance
    Session->>LLM: streamText(messages, tools)
    loop Token streaming
        LLM-->>SSE: token chunk
        SSE-->>Frontend: SSE event
    end
    alt Tool call
        LLM->>Tools: Execute tool (doc_read, web_search, etc.)
        Tools-->>LLM: Tool result
        LLM-->>SSE: Continue with tool result
    end
    SSE->>PG: Save complete response
    Frontend->>User: Display streamed response
```

## RAG Pipeline

```
1. Document content → chunked text
2. Gemini embedding model → 1024-dim vectors
3. Stored in ai_workspace_embeddings (pgvector)
4. Query: user question → embed → cosine similarity search
5. Top-K * 2 candidates retrieved
6. Re-ranked via LLM (Perplexity or configured model)
7. Top-K results injected as context into system prompt
8. LLM generates response with document references
```

## How to Rebuild the AI Feature

1. **Provider abstraction** — Define a `CopilotProvider` interface with `streamText()`, `streamObject()`, `embedding()` methods. Implement per-provider.
2. **Tool system** — Use Vercel AI SDK's `tool()` with Zod schemas. Each tool is a function with typed input/output.
3. **RAG pipeline** — Use pgvector (or Pinecone/Qdrant) for embeddings. Chunk documents, embed with any model, similarity search + re-rank.
4. **Streaming** — SSE endpoints with RxJS for accumulation and ping keepalive.
5. **Session management** — Store conversation history in database, support forking and context windows.

---

# PHASE 6 — UI / UX / DESIGN SYSTEM

## A. UI System

### Component Library (37 Components)

**Source:** `packages/frontend/component/src/ui/`

**Input:** Button, Checkbox, Radio, Switch, Input, Slider, DatePicker
**Display:** Avatar, Divider, Empty, Loading, Progress, Skeleton, Tooltip, AudioPlayer
**Composition:** Layout, Tabs, Table, Menu (desktop+mobile), Popover
**Dialog:** Modal, ConfirmModal, PromptModal, Notification (desktop+mobile), Toast
**Specialized:** DnD, DragHandle, IconPicker, Editable, Property, Masonry, ResizePanel, Scrollbar

### Design Tokens

**Source:** `@toeverything/theme` package, accessed via `cssVar()` function

- CSS custom properties: `--affine-background-primary-color`, `--affine-primary-color`, `--affine-text-primary-color`
- Dual version support: V1 (legacy) and V2 (current)
- Dark/light theme switching via `ThemeService` entity with `LiveData<ColorScheme>`

### Styling

- **Primary:** Vanilla Extract (`*.css.ts` files) — zero-runtime CSS-in-JS
- **Secondary:** Emotion (for dynamic styles and CacheProvider)
- **No Framer Motion** — CSS transitions only

## B. UX Architecture

### Navigation Model
- **Sidebar** — Workspace switcher, recent docs, favorites, collections, tags, trash
- **Workbench** — Tabbed multi-panel editor (like VS Code)
  - Split views with drag-to-resize
  - Tab reordering
  - "Open beside" for side-by-side editing

### Command Palette (⌘K)
**Source:** `modules/quicksearch/views/cmdk.tsx`

9 search providers: commands, docs, recent docs, collections, tags, journals, creation, links, external links.

### Command Registry
**Source:** `packages/frontend/core/src/commands/registry/`

Categories: `affine:general`, `affine:navigation`, `affine:creation`, `affine:layout`, `affine:pages`, `affine:edgeless`, `affine:settings`, `editor:page`, `editor:insert-object`

Keyboard shortcuts via `tinykeys` library with platform detection.

### Editor Experience
- **Page mode** — Document editing (rich text blocks)
- **Edgeless mode** — Whiteboard/canvas with shapes, connectors, mind maps
- **Inline elements** — Links, references, mentions, comments, footnotes, LaTeX
- **Slash menu** — Type `/` to insert blocks
- **Drag handles** — Reorder blocks via drag-and-drop

## C. Product Taste

AFFiNE's UI is **Notion-like with Linear polish**. It targets:
- Clean, minimal aesthetic
- Dense information display
- Keyboard-first interaction model
- Progressive disclosure (simple by default, powerful on demand)
- Dark mode as first-class citizen

## D. What to Borrow vs. Avoid

**Borrow:**
- The DI Framework pattern — clean module isolation without Redux boilerplate
- LiveData reactive pattern — simpler than RxJS alone, more powerful than useState
- Workbench/tab model — excellent multi-document UX
- Command palette with pluggable providers

**Avoid:**
- Dual Vanilla Extract + Emotion — pick one styling system
- 65 modules in one flat directory — would benefit from domain grouping
- Custom DI over well-known solutions — learning curve for new engineers

---

# PHASE 7 — ENGINEERING PRINCIPLES

## Principles This Codebase Believes In

### 1. Local-First Over Server-First
**Evidence:** All writes hit IndexedDB before cloud. App works fully offline.
**Why:** Privacy, latency, reliability. Offline-first is the hardest to add later.
**Tradeoff:** Complex sync protocol, eventual consistency challenges.

### 2. CRDT Over OT (Operational Transform)
**Evidence:** Yjs + y-octo for all document state. Binary encoding, not JSON.
**Why:** CRDTs guarantee convergence without central coordination. Enables true P2P.
**Tradeoff:** Larger binary payloads, harder to query/index document content.

### 3. Custom DI Over Off-The-Shelf State Management
**Evidence:** `@toeverything/infra` Framework class with scopes, identifiers, providers.
**Why:** Need cross-platform (React + Lit + Electron) state that isn't React-specific.
**Tradeoff:** Steep learning curve, no community ecosystem, documentation burden.

### 4. Module-Per-Feature Over Technical Layers
**Evidence:** 65 `configure*Module()` functions, each self-contained.
**Why:** Features can be added/removed independently. Clear ownership boundaries.
**Tradeoff:** Risk of inconsistency across modules, no enforced patterns.

### 5. TypeScript Strictness Over Speed
**Evidence:** `tsconfig.json` with strict mode, 160+ project references, composite builds.
**Why:** Type safety at scale, refactoring confidence.
**Tradeoff:** Slower builds, complex configuration.

### 6. Rust for Performance-Critical Paths
**Evidence:** y-octo (CRDT), native image processing, SQLite bindings, tiktoken.
**Why:** 10-100x perf gains for binary operations. Shared across Node.js and browser (WASM).
**Tradeoff:** Two-language codebase, build complexity, harder contributor onboarding.

### 7. Schema-First for Backend
**Evidence:** Prisma schema as source of truth, GraphQL Code Generator, typed queries.
**Why:** Single source of truth for data model, auto-generated types.
**Tradeoff:** Prisma limitations (no partial indexes, limited raw SQL).

### 8. Pragmatic Duplication Over Premature Abstraction
**Evidence:** Separate desktop/mobile route files, platform-specific modules.
**Why:** Platform-specific UX requirements differ enough to warrant separation.
**Tradeoff:** Code divergence over time.

## Team Assessment

- **Skill level:** Senior-to-staff. Custom DI framework, Rust CRDT, binary protocols.
- **Maturity signals:** Comprehensive CI (12 workflows), versioned sync protocol, migration system.
- **Velocity pressure:** Calendar module, media capture, MCP integration appear rushed/experimental.
- **Hidden assumptions:** Assumes Yjs expertise, assumes familiarity with custom Framework API.

---

# PHASE 8 — REBUILD & PORTING GUIDE

## A. Minimal Clone Plan

**Irreducible primitives for core value:**
1. Block-based editor (use BlockSuite, ProseMirror, or TipTap)
2. Yjs CRDT document model
3. IndexedDB persistence
4. Basic React shell with routing
5. Simple sync server (WebSocket + PostgreSQL)

**Can ignore initially:**
- AI/Copilot (add later as plugin)
- Payment/subscription
- Multi-platform (start web-only)
- Admin panel
- Calendar
- Template system

## B. Feature-by-Feature Rebuild

### Document Editor
- **Copy conceptually:** Block-based model, slash menu, inline elements
- **Reimplement:** Use TipTap or ProseMirror instead of BlockSuite for simpler setup
- **Essential deps:** Yjs, prosemirror-*, y-prosemirror
- **Hard part:** Getting edgeless/whiteboard right (canvas rendering)

### Local-First Sync
- **Copy conceptually:** Snapshot + Updates pattern, state vector diffing
- **Essential deps:** Yjs, idb (IndexedDB wrapper)
- **Deceptively simple:** The sync protocol LOOKS simple but edge cases (cross-tab coordination, reconnection, conflict resolution) are extensive

### AI Integration
- **Copy conceptually:** Provider abstraction, tool calling, SSE streaming
- **Reimplement:** Use Vercel AI SDK directly instead of custom abstraction
- **Replaceable deps:** Any vector DB instead of pgvector
- **Hard part:** RAG quality tuning, prompt engineering

### DI / State Management
- **Copy conceptually:** Service/Entity/Store pattern, LiveData
- **Simpler alternative:** Jotai atoms + React context for smaller apps
- **Preserve:** The idea of scoped services per workspace/editor

## C. Stack-Agnostic Ideas to Preserve

| Idea | Stack-Agnostic? | Notes |
|------|-----------------|-------|
| CRDT for documents | Yes | Yjs works anywhere |
| Snapshot + Updates storage | Yes | Pattern, not library |
| Module-per-feature | Yes | Organization pattern |
| Command palette with providers | Yes | UI pattern |
| Workbench with tabs | Yes | UI pattern |
| Provider factory for LLMs | Yes | Abstraction pattern |
| LiveData reactive containers | Partially | RxJS-specific but concept is universal |

## D. Suggested Architecture for Your Own App

```
your-app/
├── packages/
│   ├── editor/          # TipTap or ProseMirror + Yjs
│   ├── store/           # IndexedDB + sync protocol
│   ├── ui/              # Component library (Radix + Tailwind)
│   ├── server/          # Hono or Fastify (lighter than NestJS)
│   └── shared/          # Types, utils, DI
├── apps/
│   ├── web/             # React + Vite
│   └── desktop/         # Electron (add later)
└── tools/
```

**Simplify from AFFiNE:**
- Use Tailwind instead of Vanilla Extract + Emotion
- Use Jotai instead of custom DI framework
- Use Hono/Fastify instead of NestJS (unless you need GraphQL)
- Use Vercel AI SDK directly instead of custom provider layer
- Start with PostgreSQL + Drizzle instead of Prisma

## E. Build Order

1. **Foundations** — Monorepo setup, TypeScript, Vite, React shell
2. **Core data model** — Yjs document model, IndexedDB storage
3. **Shell and navigation** — Sidebar, router, workspace concept
4. **Critical flows** — Create/edit/delete documents, basic rich text editor
5. **Persistence and sync** — WebSocket sync server, PostgreSQL snapshots
6. **Collaboration** — Real-time cursors, presence awareness
7. **AI features** — Chat, RAG, tool calling (as plugin)
8. **Polish** — Command palette, keyboard shortcuts, themes, mobile

---

# PHASE 9 — ARCHITECTURE DIAGRAMS

## 1. System Context

```mermaid
graph TB
    USER[User] --> WEB[Web Browser]
    USER --> DESKTOP[Desktop App]
    USER --> MOBILE[Mobile App]

    WEB --> SERVER[AFFiNE Server]
    DESKTOP --> SERVER
    MOBILE --> SERVER

    SERVER --> PG[(PostgreSQL)]
    SERVER --> REDIS[(Redis)]
    SERVER --> R2[Cloudflare R2]
    SERVER --> LLM[LLM Providers<br/>OpenAI / Anthropic / Google]
    SERVER --> STRIPE[Stripe]
    SERVER --> EXA[Exa Search]
```

## 2. Frontend Architecture

```mermaid
graph TB
    subgraph "React Application"
        ROUTER[React Router] --> WORKBENCH[Workbench Entity]
        WORKBENCH --> VIEWS[View Tabs]
        VIEWS --> EDITOR[BlockSuite Editor]
        VIEWS --> SETTINGS[Settings Dialogs]
        VIEWS --> SIDEBAR[App Sidebar]
    end

    subgraph "DI Framework"
        FW[Framework Container] --> SERVICES[65 Services]
        SERVICES --> LIVEDATA[LiveData Observables]
        LIVEDATA --> HOOKS[useLiveData Hooks]
        HOOKS --> ROUTER
    end

    subgraph "Storage (SharedWorker)"
        NBSTORE[StoreManagerClient] --> IDB[(IndexedDB)]
        NBSTORE --> CLOUD[Cloud Sync]
        NBSTORE --> BC[BroadcastChannel]
    end

    EDITOR --> NBSTORE
    SERVICES --> NBSTORE
```

## 3. Backend Architecture

```mermaid
graph TB
    subgraph "NestJS Server"
        GQL[GraphQL API] --> AUTH[Auth Module]
        GQL --> WORKSPACE[Workspace Module]
        GQL --> DOC[Doc Module]
        GQL --> STORAGE[Storage Module]

        SYNC[Sync Gateway<br/>Socket.IO] --> DOC_STORE[Doc Storage]

        subgraph "Plugins"
            COPILOT[Copilot AI]
            PAYMENT[Payment/Stripe]
            OAUTH[OAuth]
            INDEXER[Indexer]
            CALENDAR[Calendar]
        end
    end

    AUTH --> PG[(PostgreSQL)]
    DOC_STORE --> PG
    COPILOT --> LLM[LLM APIs]
    COPILOT --> PG
    STORAGE --> R2[Cloudflare R2]
    PAYMENT --> STRIPE[Stripe API]
```

## 4. Data Model (Key Entities)

```mermaid
erDiagram
    User ||--o{ WorkspaceUserRole : "belongs to"
    Workspace ||--o{ WorkspaceUserRole : "has members"
    Workspace ||--o{ WorkspaceDoc : "contains"
    Workspace ||--o{ Blob : "stores files"
    Workspace ||--o{ Comment : "has comments"

    Snapshot ||--o{ Update : "merges from"
    Snapshot ||--o{ SnapshotHistory : "history"
    Snapshot ||--o{ AiWorkspaceEmbedding : "embeddings"

    User ||--o{ AiSession : "chats"
    AiSession ||--o{ AiSessionMessage : "messages"
    AiSession }o--|| AiPrompt : "uses prompt"
    AiPrompt ||--o{ AiPromptMessage : "template"

    User ||--o{ Subscription : "subscribes"
    Subscription }o--|| Workspace : "for workspace"
```

## 5. Sync Protocol Sequence

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant IDB as IndexedDB
    participant WS as WebSocket
    participant SRV as Server
    participant PG as PostgreSQL
    participant C2 as Client 2

    C1->>IDB: pushDocUpdate(binary)
    C1->>WS: space:push-doc-update
    WS->>SRV: Receive
    SRV->>PG: INSERT update
    SRV->>SRV: Emit event
    SRV->>C2: space:broadcast-doc-updates
    C2->>C2: applyUpdate(ydoc)
    C2->>IDB: Persist locally

    Note over C1,C2: On reconnect
    C2->>WS: space:load-doc (stateVector)
    WS->>SRV: Compute diff
    SRV->>PG: Load snapshot
    SRV-->>C2: Missing updates only
```

---

# PHASE 10 — FINAL DELIVERABLE SUMMARY

## 1. Executive Summary

AFFiNE is a **local-first, CRDT-native collaborative workspace** that merges docs, whiteboards, and databases into a single app. Built as a TypeScript + Rust monorepo, it runs on web, desktop (Electron), and mobile (Capacitor). Its architecture centers on a custom DI framework, Yjs-based document model, and a sophisticated multi-provider AI system.

## 2. What Makes It Notable

- **True local-first:** All data persists locally before syncing — the app works fully offline
- **Custom DI framework:** `@toeverything/infra` provides scoped dependency injection across React, Lit, and Electron
- **CRDT-native:** Every document is a Yjs binary — no JSON serialization, mathematically conflict-free
- **Production AI system:** Multi-provider LLM with RAG, tool calling, workflow orchestration, and streaming
- **BlockSuite editor:** Custom block-based editor supporting both document and whiteboard modes

## 3. Strengths

- Elegant storage abstraction (same interface for IDB/SQLite/Cloud)
- Sophisticated sync protocol with versioning and compression
- Clean module isolation (65 independently-registered modules)
- Multi-platform from single codebase
- AI architecture that's provider-agnostic and extensible

## 4. Weaknesses / Tech Debt

- Custom DI framework is powerful but has steep learning curve and no community
- 65 flat modules could benefit from domain grouping
- Dual styling systems (Vanilla Extract + Emotion) add complexity
- Some features appear rushed (calendar, MCP, media capture)
- Prisma limitations require raw SQL workarounds for partial indexes
- BlockSuite is tightly coupled — hard to swap editor

## 5. Key Files Worth Studying

| Priority | File | Why |
|----------|------|-----|
| 1 | `packages/frontend/apps/web/src/app.tsx` | Boot sequence |
| 2 | `packages/common/infra/src/framework/core/framework.ts` | DI container |
| 3 | `packages/frontend/core/src/modules/index.ts` | Module registry |
| 4 | `packages/backend/server/src/app.module.ts` | Backend composition |
| 5 | `packages/backend/server/schema.prisma` | Data model |
| 6 | `packages/common/nbstore/src/storage/doc.ts` | Storage interface |
| 7 | `packages/backend/server/src/core/sync/gateway.ts` | Sync protocol |
| 8 | `packages/backend/server/src/plugins/copilot/controller.ts` | AI streaming |
| 9 | `packages/common/infra/src/livedata/` | Reactive state |
| 10 | `blocksuite/framework/store/src/` | Editor CRDT store |

## 6. Glossary

| Term | Meaning |
|------|---------|
| **BlockSuite** | Custom block-based editor framework built with Lit web components |
| **y-octo** | Rust implementation of Yjs CRDT, used for performance-critical merge operations |
| **nbstore** | "Notebook store" — unified storage abstraction layer for docs and blobs |
| **Framework** | Custom DI container class from `@toeverything/infra` |
| **LiveData** | RxJS Observable extension with synchronous `.value` access |
| **Edgeless** | Whiteboard/canvas mode (vs. "Page" mode for documents) |
| **Snapshot** | Merged CRDT state stored as binary blob in database |
| **Update** | Unmerged CRDT operation queued for lazy squashing |
| **SpaceStorage** | Abstract factory providing DocStorage + BlobStorage per workspace |
| **Awareness** | Yjs protocol for real-time presence (cursors, selections) |
| **Flavor** | Backend deployment mode (graphql, sync, doc, front) |
| **Copilot** | AI assistant plugin supporting multiple LLM providers |
| **Scope** | DI container hierarchy level (Root → Server → Workspace → Editor → View) |
| **Entity** | DI component created fresh each time (factory pattern) |
| **Service** | DI component cached per scope (singleton-like) |
| **Store** | DI component for state management (cached per scope) |
