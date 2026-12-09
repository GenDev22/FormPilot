# Mermaid diagrams (proposed, not deployed)

## System and deployment
```mermaid
flowchart LR
 U[User] --> W[Static web / Pages]
 U --> E[Chrome side panel]
 U --> C[Local paired companion]
 E -->|minimized metadata| API[FastAPI domain / synthetic Render]
 W --> API
 C -->|selected source and candidates over authenticated HTTPS| API
 C -->|local only| L[Local Ollama]
 API -->|user-scoped queries| DB[(Supabase Postgres / pgvector)]
 API -->|private user-scoped access| S[(Supabase Storage)]
 AIClient[Connected AI client] -->|audience-bound OAuth| MCP[MCP HTTP adapter]
 MCP --> API
 API -. separately approved provider + data category only .-> Cloud[Cloud inference]
```
## Browser: explicit inspect and approval
```mermaid
sequenceDiagram
 actor U as User
 participant X as Extension
 participant A as API
 participant D as User-scoped data
 U->>X: Invoke extension; Inspect
 X->>X: Filter visible safe controls, fingerprint
 X->>A: Metadata only (no current values or path)
 A->>D: Authenticated scoped verified facts
 D-->>A: Authorized facts and evidence
 A-->>X: Proposals or abstentions
 X-->>U: Origin, answer, evidence, status
 U->>X: Approve one field
 X->>X: Recheck tab, document, fingerprint, safety
 X->>X: Fill approved value or refuse
 Note over U,X: User reviews and submits manually
```
## Document ingestion (companion is not a hosted API)
```mermaid
sequenceDiagram
 actor U as User
 participant W as Web
 participant A as API
 participant S as Private storage
 participant C as Local companion
 participant M as Local model
 U->>W: Consent to hosted storage; select file
 W->>A: Authenticated upload intent
 A-->>W: Short-lived scoped upload
 W->>S: Upload bounded file
 U->>C: Start local processing
 C->>A: Request authorized selected document
 A-->>C: Short-lived user-scoped access
 C->>S: Retrieve selected object
 C->>C: Sandboxed parse and chunk
 C->>M: Local-only inference/embeddings
 M-->>C: Candidates with source positions
 C->>A: Save user-owned candidates/chunks
 A-->>W: Review candidates
 U->>W: Verify or reject each fact
```
## Remote MCP authorization
```mermaid
sequenceDiagram
 actor U as User
 participant C as Client
 participant M as MCP resource server
 participant AS as Authorization server
 participant D as Domain and user-scoped DB
 C->>M: Request /mcp
 M-->>C: 401 + protected-resource metadata
 C->>AS: Discover metadata; register/pre-register
 C->>AS: Authorization request + resource + PKCE
 AS->>U: Authenticate, display client/scopes
 U-->>AS: Explicit grant
 AS-->>C: Authorization code
 C->>AS: Code + verifier + resource
 AS-->>C: Audience-bound access token
 C->>M: Tool call + token
 M->>M: Validate issuer, audience, scope, expiry, revocation
 M->>D: Authorized operation; independent DB identity
 D-->>M: Minimal owned data
 M-->>C: Bounded result with source
```
## Agent collaboration and locks
```mermaid
flowchart TD
 PO[Product owner approval] --> I[GitHub issue with exact scope]
 I --> LOCK[Integration owner assigns non-overlapping file lock]
 LOCK --> B[One task branch and accountable implementer]
 B --> PR[Pull request + tests + ADR if needed]
 PR --> REV[Independent review and CI]
 REV --> INT[Integration owner reviews / integrates]
 INT --> RELEASE[Owner approves release gate]
```
