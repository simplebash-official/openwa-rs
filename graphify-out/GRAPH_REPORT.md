# Graph Report - openwa-rs  (2026-10-13)

## Corpus Check
- 93 files · ~36,343 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 1198 nodes · 2841 edges · 69 communities (62 shown, 1 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS · INFERRED: 2 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `cb254ee8`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- OpenWAClient
- src/webhook.rs
- new_features_test.rs
- ChatsResource
- PluginsResource
- StatusResource
- OpenWAError
- InfraResource
- IntegrationResource
- SessionsResource
- ContactsResource
- MessagesResource
- WebhooksResource
- String
- group.rs
- Self
- session.rs
- ChannelsResource
- message.rs
- MediaResource
- AuthKeysResource
- CatalogResource
- LabelsResource
- AutomationResource
- SuccessResult
- EventStream
- TemplatesResource
- ReconnectingEventStream
- Chapter 4: Messages & Media
- AdminResource
- HealthResource
- StatsResource
- openwa-rs
- types.rs
- SearchResource
- 1. Chat Operations
- .history
- Transport
- Chapter 3: Sessions & Phone Pairing
- 2. WhatsApp Status (Stories)
- resources/mod.rs
- SettingsResource
- .execute
- Chapter 1: Getting Started
- Chapter 7: Webhooks & Security
- .list
- WSSubscribeRequest
- .create_link
- 3. Observability & Health Probes
- MetricsResource
- Chapter 2: Architecture & Design
- Chapter 11: API Reference Matrix
- ParticipantsResult
- Chapter 8: Real-Time WebSocket Events
- Chapter 9: Error Handling & Retry Policies
- main
- main
- main
- main
- SetProfilePictureRequest
- OpenWA Rust SDK Documentation
- DemoteChannelAdminRequest
- openwa

## God Nodes (most connected - your core abstractions)
1. `OpenWAError` - 274 edges
2. `Transport` - 91 edges
3. `SuccessResult` - 62 edges
4. `MessagesResource` - 35 edges
5. `SessionsResource` - 35 edges
6. `OpenWAClient` - 28 edges
7. `GroupsResource` - 28 edges
8. `PluginsResource` - 21 edges
9. `InfraResource` - 20 edges
10. `EventStream` - 19 edges

## Surprising Connections (you probably didn't know these)
- `test_fetch_all_pages_pagination()` --calls--> `fetch_all_pages()`  [INFERRED]
  tests/new_features_test.rs → src/pagination.rs
- `main()` --calls--> `verify_signature()`  [INFERRED]
  examples/webhook_server.rs → src/webhook.rs
- `encode_path_segment()` --references--> `String`  [EXTRACTED]
  src/transport.rs → src/webhook.rs
- `LabelChat` --references--> `String`  [EXTRACTED]
  src/types/label.rs → src/webhook.rs
- `OpenWAClient` --references--> `Transport`  [EXTRACTED]
  src/client.rs → src/transport.rs

## Import Cycles
- None detected.

## Communities (69 total, 1 thin omitted)

### Community 0 - "OpenWAClient"
Cohesion: 0.06
Nodes (23): HeaderName, HeaderValue, OpenWAClient, OpenWAClientBuilder, Arc, Default, Duration, HeaderMap (+15 more)

### Community 1 - "src/webhook.rs"
Cohesion: 0.06
Nodes (43): Display, Err, main(), Formatter, FromRequest, FromStr, Rejection, Request (+35 more)

### Community 2 - "new_features_test.rs"
Cohesion: 0.06
Nodes (23): Client, Fut, PhantomData, OpenWAApiError, OpenWARateLimitError, parse_error_body(), Duration, Error (+15 more)

### Community 3 - "ChatsResource"
Cohesion: 0.10
Nodes (21): ChatsResource, Arc, Option, Result, Self, Vec, ArchiveChatRequest, ChatPresence (+13 more)

### Community 4 - "PluginsResource"
Cohesion: 0.12
Nodes (18): PluginsResource, Arc, Result, Self, Value, Vec, InstallPluginRequest, InstallPluginUrlRequest (+10 more)

### Community 5 - "StatusResource"
Cohesion: 0.12
Nodes (22): Arc, Result, Self, Vec, StatusResource, AsRef, Error, Into (+14 more)

### Community 6 - "OpenWAError"
Cohesion: 0.16
Nodes (9): OpenWAError, Box, GroupsResource, Arc, Option, Result, Self, Vec (+1 more)

### Community 7 - "InfraResource"
Cohesion: 0.12
Nodes (19): InfraResource, Arc, Result, Self, Vec, CurrentEngineResponse, EngineInfo, ImportDataRequest (+11 more)

### Community 8 - "IntegrationResource"
Cohesion: 0.12
Nodes (17): IntegrationResource, Arc, Result, Self, Value, Vec, CreateIntegrationInstanceRequest, IngressUrl (+9 more)

### Community 9 - "SessionsResource"
Cohesion: 0.13
Nodes (7): Arc, Option, Result, Self, Vec, SessionsResource, SessionResponse

### Community 10 - "ContactsResource"
Cohesion: 0.12
Nodes (17): ContactsResource, Arc, Option, Result, Self, Vec, CheckNumberResponse, ContactPhoneResponse (+9 more)

### Community 11 - "MessagesResource"
Cohesion: 0.15
Nodes (6): MessagesResource, AsRef, Path, Response, Result, MessageResponse

### Community 12 - "WebhooksResource"
Cohesion: 0.14
Nodes (18): Arc, Option, Result, Self, Vec, WebhooksResource, CreateWebhookRequest, DeliveryFailureQuery (+10 more)

### Community 13 - "String"
Cohesion: 0.16
Nodes (16): From, ForwardMessageRequest, PinMessageRequest, ReactMessageRequest, AsRef, Error, Into, Path (+8 more)

### Community 14 - "group.rs"
Cohesion: 0.11
Nodes (22): main(), Box, Error, Result, CreateGroupRequest, GroupInfo, GroupJoinInfo, GroupMembershipRequest (+14 more)

### Community 15 - "Self"
Cohesion: 0.15
Nodes (8): I, BulkMessageBuilder, PollBuilder, Into, Option, Self, Vec, TextRequestBuilder

### Community 16 - "session.rs"
Cohesion: 0.10
Nodes (21): main(), Box, Error, Result, AccountRestriction, CreateSessionRequest, ListSessionsQuery, PairingCodeRequest (+13 more)

### Community 17 - "ChannelsResource"
Cohesion: 0.15
Nodes (14): ChannelsResource, Arc, Option, Result, Self, Vec, ChannelMessage, ChannelRecord (+6 more)

### Community 18 - "message.rs"
Cohesion: 0.17
Nodes (23): BatchStatusResponse, BulkMediaDto, BulkMessageContent, BulkMessageItem, BulkMessageOptions, BulkMessageResponse, ChatHistoryMessage, ChatHistoryQuery (+15 more)

### Community 19 - "MediaResource"
Cohesion: 0.14
Nodes (16): MediaResource, Arc, Result, Self, ConvertedMedia, guess_mime_type(), MediaConversionStatus, MediaConvertRequest (+8 more)

### Community 20 - "AuthKeysResource"
Cohesion: 0.17
Nodes (14): AuthKeysResource, Arc, Result, Self, Vec, ApiKeyCreatedResponse, ApiKeyRecord, ApiKeyRole (+6 more)

### Community 21 - "CatalogResource"
Cohesion: 0.14
Nodes (16): CatalogResource, Arc, Option, Result, Self, CatalogInfo, CatalogProduct, ListProductsQuery (+8 more)

### Community 22 - "LabelsResource"
Cohesion: 0.16
Nodes (10): LabelsResource, Arc, Result, Self, Vec, AddLabelRequest, LabelChat, LabelRecord (+2 more)

### Community 23 - "AutomationResource"
Cohesion: 0.17
Nodes (12): AutomationResource, Arc, Result, Self, Vec, AutomationRule, CreateAutomationRuleRequest, Into (+4 more)

### Community 24 - "SuccessResult"
Cohesion: 0.13
Nodes (5): Result, MarkChatReadRequest, MarkChatUnreadRequest, SubscribePresenceRequest, SuccessResult

### Community 25 - "EventStream"
Cohesion: 0.16
Nodes (9): AtomicBool, EventStream, Arc, Option, Result, Self, UnboundedReceiver, UnboundedSender (+1 more)

### Community 26 - "TemplatesResource"
Cohesion: 0.21
Nodes (9): Arc, Result, Self, Vec, TemplatesResource, CreateTemplateRequest, Option, TemplateRecord (+1 more)

### Community 27 - "ReconnectingEventStream"
Cohesion: 0.22
Nodes (9): ReconnectConfig, ReconnectingEventStream, Default, Duration, Into, Option, Result, Self (+1 more)

### Community 28 - "Chapter 4: Messages & Media"
Cohesion: 0.13
Nodes (15): 1. Text Messages, 2. Media Messages (Images, Videos, Documents), 3. Audio & Voice Notes (PTT), 4. Interactive Polls, 5. Message Reactions, Edits & Deletion, 6. Streaming & Downloading Media to Disk, 7. Bulk Message Batches, Adding a Reaction (Emoji) (+7 more)

### Community 29 - "AdminResource"
Cohesion: 0.26
Nodes (3): AdminResource, Arc, Self

### Community 30 - "HealthResource"
Cohesion: 0.22
Nodes (8): HealthResource, Arc, Result, Self, HealthProbeResponse, HealthResponse, Option, Value

### Community 31 - "StatsResource"
Cohesion: 0.23
Nodes (8): Arc, Result, Self, StatsResource, MessageStats, Option, SessionStats, SessionStatsOverview

### Community 34 - "openwa-rs"
Cohesion: 0.15
Nodes (13): ⚙️ Advanced Configuration & Custom Retries, 🛠 Complete API Domain Directory, 📚 Documentation & Guides, ✨ Features, 📦 Installation, 📄 License, openwa-rs, 🚀 Quick Start (+5 more)

### Community 35 - "types.rs"
Cohesion: 0.26
Nodes (12): EventPayload, Default, Option, Value, WSErrorResponse, WSEventMessage, WSPingRequest, WSPongResponse (+4 more)

### Community 36 - "SearchResource"
Cohesion: 0.22
Nodes (9): Arc, Result, Self, SearchResource, Option, Vec, SearchMessagesParams, SearchMessagesResponse (+1 more)

### Community 37 - "1. Chat Operations"
Cohesion: 0.17
Nodes (12): 1. Chat Operations, 2. Group Administration, 3. Channels (Newsletters), Chapter 5: Chats, Groups & Channels, Creating a Group, Group Settings & Ephemeral Disappearing Messages, Invite Links & Join Codes, Listing Chats with Paging (+4 more)

### Community 38 - ".history"
Cohesion: 0.20
Nodes (7): Arc, Option, Self, Vec, ListMessagesQuery, MessageRecord, ReactionRecord

### Community 39 - "Transport"
Cohesion: 0.27
Nodes (8): ProfileResource, Arc, Self, encode_path_segment(), Duration, HeaderMap, Self, Transport

### Community 40 - "Chapter 3: Sessions & Phone Pairing"
Cohesion: 0.18
Nodes (11): 1. Session Lifecycle State Machine, 2. Creating a Session, 3. Phone Pairing Workflows, 4. Session Operations, 5. Setting Presence & Availability, Chapter 3: Sessions & Phone Pairing, Listing Sessions, Method A: Pairing via QR Code (+3 more)

### Community 41 - "2. WhatsApp Status (Stories)"
Cohesion: 0.18
Nodes (11): 1. Contact Verification & Profiles, 2. WhatsApp Status (Stories), 3. WhatsApp Business Labels, Attaching and Detaching Labels to Customer Chats, Chapter 6: Contacts, Status Stories & Labels, Checking if a Phone Number is Registered on WhatsApp, Fetching Contact Profiles & Avatars, Managing Labels (+3 more)

### Community 42 - "resources/mod.rs"
Cohesion: 0.25
Nodes (6): AuditResource, Arc, Self, CallsResource, Arc, Self

### Community 43 - "SettingsResource"
Cohesion: 0.27
Nodes (6): Arc, Result, Self, SettingsResource, Value, SystemSettings

### Community 44 - ".execute"
Cohesion: 0.33
Nodes (7): Method, Option, Response, Result, T, Value, Vec

### Community 45 - "Chapter 1: Getting Started"
Cohesion: 0.22
Nodes (9): 1. Prerequisites, 2. Adding the Dependency, 3. Client Initialization, 4. Sending Your First Message, Advanced Builder Initialization, Available Feature Flags, Chapter 1: Getting Started, Next Steps (+1 more)

### Community 46 - "Chapter 7: Webhooks & Security"
Cohesion: 0.22
Nodes (9): 1. Registering Webhooks, 2. Webhook Security: HMAC-SHA256 Signatures, 3. Webhook Server Integrations, 4. Standard Event Types, Chapter 7: Webhooks & Security, Constant-Time Verification, Option A: Turnkey Axum Webhook Extractor (`feature = "axum"`), Option B: Standalone Hyper / Tokio Webhook Server (+1 more)

### Community 47 - ".list"
Cohesion: 0.28
Nodes (7): Option, Result, Vec, AuditLogEntry, AuditLogsQuery, Option, Value

### Community 49 - "WSSubscribeRequest"
Cohesion: 0.39
Nodes (4): Into, Self, Vec, WSSubscribeRequest

### Community 50 - ".create_link"
Cohesion: 0.29
Nodes (5): Result, CallLinkRequest, CallLinkResponse, Into, Self

### Community 51 - "3. Observability & Health Probes"
Cohesion: 0.29
Nodes (7): 1. Scoped API Key Management, 2. Infrastructure & Configuration, 3. Observability & Health Probes, Chapter 10: Administration, Operations & Observability, Kubernetes / Docker Health Checks, Prometheus Metrics, System Stats & Audit Logs

### Community 52 - "MetricsResource"
Cohesion: 0.38
Nodes (4): MetricsResource, Arc, Result, Self

### Community 54 - "Chapter 2: Architecture & Design"
Cohesion: 0.33
Nodes (6): 1. High-Level Architecture, 2. WhatsApp Identifier Path Encoding, 3. Credential Protection & Redirect Fencing, 4. Multi-Engine Abstraction, 5. Global Validation Pipe Strictness, Chapter 2: Architecture & Design

### Community 55 - "Chapter 11: API Reference Matrix"
Cohesion: 0.33
Nodes (6): 1. Sessions (`client.sessions()`), 2. Messages (`client.messages()`), 3. Chats (`client.chats()`), 4. Groups (`client.groups()`), 5. Webhooks, Status, Channels, Contacts & Admin, Chapter 11: API Reference Matrix

### Community 56 - "ParticipantsResult"
Cohesion: 0.47
Nodes (5): ChatKind, ParticipantResult, ParticipantsResult, Option, Vec

### Community 57 - "Chapter 8: Real-Time WebSocket Events"
Cohesion: 0.40
Nodes (5): 1. Enabling the `events` Feature, 2. Basic EventStream Connection, 3. Subscription Scopes & Topic Filters, 4. Resilient Auto-Reconnection: `ReconnectingEventStream`, Chapter 8: Real-Time WebSocket Events

### Community 58 - "Chapter 9: Error Handling & Retry Policies"
Cohesion: 0.40
Nodes (5): 1. Error Taxonomy: `OpenWAError`, 2. WhatsApp Anti-Spam: `SEND_PACING_LIMITED` vs HTTP 429, 3. Method Idempotency Fencing, 4. Customizing the Retry Policy, Chapter 9: Error Handling & Retry Policies

### Community 59 - "main"
Cohesion: 0.40
Nodes (4): main(), Box, Error, Result

### Community 60 - "main"
Cohesion: 0.40
Nodes (4): main(), Box, Error, Result

### Community 61 - "main"
Cohesion: 0.40
Nodes (4): main(), Box, Error, Result

### Community 62 - "main"
Cohesion: 0.40
Nodes (4): main(), Box, Error, Result

### Community 63 - "SetProfilePictureRequest"
Cohesion: 0.40
Nodes (4): Option, SetProfileNameRequest, SetProfilePictureRequest, SetProfileStatusRequest

### Community 65 - "OpenWA Rust SDK Documentation"
Cohesion: 0.50
Nodes (4): 🛠 Compatibility & MSRV, 🧭 Documentation Map, OpenWA Rust SDK Documentation, ⚡ Quick Feature Lookup

### Community 66 - "DemoteChannelAdminRequest"
Cohesion: 0.50
Nodes (3): DemoteChannelAdminRequest, Into, Self

## Knowledge Gaps
- **86 isolated node(s):** `openwa`, `ChatKind`, `WebhookDelivery<T>`, `✨ Features`, `📚 Documentation & Guides` (+81 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 280 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `String` connect `String` to `OpenWAClient`, `src/webhook.rs`, `new_features_test.rs`, `ChatsResource`, `PluginsResource`, `StatusResource`, `OpenWAError`, `InfraResource`, `IntegrationResource`, `SessionsResource`, `ContactsResource`, `MessagesResource`, `WebhooksResource`, `group.rs`, `Self`, `session.rs`, `ChannelsResource`, `message.rs`, `MediaResource`, `AuthKeysResource`, `CatalogResource`, `LabelsResource`, `AutomationResource`, `SuccessResult`, `EventStream`, `TemplatesResource`, `ReconnectingEventStream`, `HealthResource`, `StatsResource`, `types.rs`, `SearchResource`, `.history`, `Transport`, `.list`, `WSSubscribeRequest`, `.create_link`, `MetricsResource`, `ParticipantsResult`, `SetProfilePictureRequest`, `DemoteChannelAdminRequest`?**
  _High betweenness centrality (0.400) - this node is a cross-community bridge._
- **Why does `OpenWAError` connect `OpenWAError` to `OpenWAClient`, `new_features_test.rs`, `ChatsResource`, `PluginsResource`, `StatusResource`, `InfraResource`, `IntegrationResource`, `SessionsResource`, `ContactsResource`, `MessagesResource`, `WebhooksResource`, `String`, `ChannelsResource`, `message.rs`, `MediaResource`, `AuthKeysResource`, `CatalogResource`, `LabelsResource`, `AutomationResource`, `SuccessResult`, `EventStream`, `TemplatesResource`, `ReconnectingEventStream`, `HealthResource`, `StatsResource`, `SearchResource`, `.history`, `Transport`, `resources/mod.rs`, `SettingsResource`, `.execute`, `.list`, `.create_link`, `MetricsResource`?**
  _High betweenness centrality (0.341) - this node is a cross-community bridge._
- **Why does `Transport` connect `Transport` to `OpenWAClient`, `new_features_test.rs`, `ChatsResource`, `PluginsResource`, `StatusResource`, `OpenWAError`, `InfraResource`, `IntegrationResource`, `SessionsResource`, `ContactsResource`, `MessagesResource`, `WebhooksResource`, `String`, `ChannelsResource`, `MediaResource`, `AuthKeysResource`, `CatalogResource`, `LabelsResource`, `AutomationResource`, `TemplatesResource`, `AdminResource`, `HealthResource`, `StatsResource`, `SearchResource`, `.history`, `resources/mod.rs`, `SettingsResource`, `.execute`, `MetricsResource`?**
  _High betweenness centrality (0.143) - this node is a cross-community bridge._
- **What connects `openwa`, `ChatKind`, `WebhookDelivery<T>` to the rest of the system?**
  _86 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `OpenWAClient` be split into smaller, more focused modules?**
  _Cohesion score 0.06398730830248546 - nodes in this community are weakly interconnected._
- **Should `src/webhook.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.061683599419448475 - nodes in this community are weakly interconnected._
- **Should `new_features_test.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.05656565656565657 - nodes in this community are weakly interconnected._