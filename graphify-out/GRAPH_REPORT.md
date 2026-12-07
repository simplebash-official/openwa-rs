# Graph Report - openwa-rs  (2026-12-07)

## Corpus Check
- 94 files · ~36,343 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 3 file(s) not represented in the graph (top: (none) 3)

## Summary
- 1071 nodes · 2307 edges · 68 communities (50 shown, 18 thin omitted)
- Extraction: 79% EXTRACTED · 21% INFERRED · 0% AMBIGUOUS · INFERRED: 485 edges (avg confidence: 0.63)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `0d793014`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- transport.rs
- src/webhook.rs
- new_features_test.rs
- ChatsResource
- PluginsResource
- StatusResource
- GroupsResource
- InfraResource
- IntegrationResource
- SessionsResource
- ContactsResource
- MessagesResource
- WebhooksResource
- MessageResponse
- OpenWAClient
- builders.rs
- SessionStatus
- ChannelsResource
- message.rs
- WebhookEvent
- AuthKeysResource
- CatalogResource
- LabelsResource
- AutomationResource
- ProfileResource
- EventStream
- TemplatesResource
- ReconnectingEventStream
- Chapter 4: Messages & Media
- Transport
- HealthResource
- StatsResource
- openwa-rs
- types.rs
- SearchResource
- 1. Chat Operations
- OpenWAError
- Chapter 3: Sessions & Phone Pairing
- 2. WhatsApp Status (Stories)
- test
- deserialize
- lib.rs
- Chapter 1: Getting Started
- Chapter 7: Webhooks & Security
- PollBuilder
- webhook_test.rs
- events/client.rs
- resources/calls.rs
- 3. Observability & Health Probes
- SendTextRequest
- Chapter 2: Architecture & Design
- Chapter 11: API Reference Matrix
- Chapter 8: Real-Time WebSocket Events
- Chapter 9: Error Handling & Retry Policies
- interactive_poll.rs
- WSServerMessage
- .from_request
- SendAudioRequest
- OpenWA Rust SDK Documentation
- .send_template
- openwa

## God Nodes (most connected - your core abstractions)
1. `OpenWAError` - 287 edges
2. `encode_path_segment()` - 200 edges
3. `Transport` - 88 edges
4. `SuccessResult` - 61 edges
5. `OpenWAClient` - 36 edges
6. `MessagesResource` - 34 edges
7. `SessionsResource` - 34 edges
8. `WebhookEvent` - 34 edges
9. `GroupsResource` - 27 edges
10. `PluginsResource` - 20 edges

## Surprising Connections (you probably didn't know these)
- `main()` --calls--> `verify_signature()`  [INFERRED]
  examples/webhook_server.rs → src/webhook.rs
- `test_fetch_all_pages_pagination()` --calls--> `fetch_all_pages()`  [INFERRED]
  tests/new_features_test.rs → src/pagination.rs
- `test_verify_signature_malformed_header()` --calls--> `verify_signature()`  [INFERRED]
  tests/webhook_test.rs → src/webhook.rs
- `test_verify_signature_tampered_payload()` --calls--> `verify_signature()`  [INFERRED]
  tests/webhook_test.rs → src/webhook.rs
- `test_verify_signature_valid()` --calls--> `verify_signature()`  [INFERRED]
  tests/webhook_test.rs → src/webhook.rs

## Import Cycles
- 1-file cycle: `src/webhook.rs -> src/webhook.rs`
- 2-file cycle: `src/lib.rs -> src/webhook.rs -> src/lib.rs`

## Communities (68 total, 18 thin omitted)

### Community 0 - "transport.rs"
Cohesion: 0.08
Nodes (3): OpenWAClientBuilder, RetryPolicy, PATH_SEGMENT_ENCODE_SET

### Community 1 - "src/webhook.rs"
Cohesion: 0.07
Nodes (21): CallOutcomeData, CallReceivedData, GroupChanges, GroupJoinRequestData, GroupMembershipChangeData, GroupUpdateData, HmacSha256, MessageAckData (+13 more)

### Community 2 - "new_features_test.rs"
Cohesion: 0.08
Nodes (9): DEFAULT_PAGE_LIMIT, fetch_all_pages(), Paginator, ConvertedMedia, guess_mime_type(), MediaConvertRequest, read_file_as_base64(), test_fetch_all_pages_pagination() (+1 more)

### Community 3 - "ChatsResource"
Cohesion: 0.08
Nodes (17): ChatsResource, ArchiveChatRequest, ChatPresence, ChatState, Paused, Recording, Typing, DeleteChatRequest (+9 more)

### Community 4 - "PluginsResource"
Cohesion: 0.13
Nodes (9): PluginsResource, InstallPluginRequest, InstallPluginUrlRequest, PluginCatalogItem, PluginConfigRequest, PluginConfigUi, PluginHealthResponse, PluginRecord (+1 more)

### Community 5 - "StatusResource"
Cohesion: 0.14
Nodes (10): StatusResource, SendImageStatusRequest, SendMediaStatusRequest, SendTextStatusRequest, SendVideoStatusRequest, SendVoiceStatusRequest, StatusContact, StatusMediaInput (+2 more)

### Community 6 - "GroupsResource"
Cohesion: 0.06
Nodes (24): GroupsResource, ChatKind, Broadcast, Channel, Group, Individual, Status, Unknown (+16 more)

### Community 7 - "InfraResource"
Cohesion: 0.09
Nodes (13): InfraResource, CurrentEngineResponse, EngineInfo, ImportDataRequest, ImportStorageRequest, InfraConfig, InfraHealth, InfraStatus (+5 more)

### Community 8 - "IntegrationResource"
Cohesion: 0.13
Nodes (7): IntegrationResource, CreateIntegrationInstanceRequest, IngressUrl, IntegrationInstance, RedriveResponse, RegenerateSecretResponse, UpdateIntegrationInstanceRequest

### Community 9 - "SessionsResource"
Cohesion: 0.09
Nodes (14): SessionsResource, AccountRestriction, CreateSessionRequest, ListSessionsQuery, PairingCodeRequest, PairingCodeResponse, QrCodeResponse, SessionConfig (+6 more)

### Community 10 - "ContactsResource"
Cohesion: 0.11
Nodes (11): ContactsResource, encode_path_segment(), CheckNumberResponse, ContactPhoneResponse, ContactRecord, ListContactsQuery, ProfilePictureResponse, ProfilePicturesResponse (+3 more)

### Community 11 - "MessagesResource"
Cohesion: 0.15
Nodes (5): MessagesResource, BatchStatusResponse, ReactionRecord, ReplyMessageRequest, SendLocationRequest

### Community 12 - "WebhooksResource"
Cohesion: 0.15
Nodes (7): WebhooksResource, CreateWebhookRequest, DeliveryFailureQuery, UpdateWebhookRequest, WebhookDeliveryFailure, WebhookRecord, WebhookTestResponse

### Community 13 - "MessageResponse"
Cohesion: 0.16
Nodes (4): ClickButtonRequest, ForwardMessageRequest, MessageResponse, SendMediaRequest

### Community 15 - "builders.rs"
Cohesion: 0.16
Nodes (6): BulkMessageBuilder, BulkMediaDto, BulkMessageContent, BulkMessageItem, BulkMessageOptions, SendBulkRequest

### Community 16 - "SessionStatus"
Cohesion: 0.20
Nodes (10): SessionStatus, ActionRequired, Authenticating, Created, Disconnected, Failed, Initializing, QrReady (+2 more)

### Community 17 - "ChannelsResource"
Cohesion: 0.13
Nodes (9): ChannelsResource, ChannelMessage, ChannelRecord, CreateChannelRequest, DemoteChannelAdminRequest, ListChannelMessagesQuery, MuteChannelRequest, SubscribeChannelRequest (+1 more)

### Community 18 - "message.rs"
Cohesion: 0.15
Nodes (8): BulkMessageResponse, ChatHistoryMessage, ChatHistoryQuery, EditMessageRequest, ListMessagesQuery, MessageMedia, MessageRecord, SendContactRequest

### Community 19 - "WebhookEvent"
Cohesion: 0.06
Nodes (27): String, WebhookDelivery<T>, WebhookEvent, All, CallAccepted, CallMissed, CallReceived, CallRejected (+19 more)

### Community 20 - "AuthKeysResource"
Cohesion: 0.15
Nodes (11): AuthKeysResource, ApiKeyCreatedResponse, ApiKeyRecord, ApiKeyRole, Admin, Operator, Viewer, AuthValidateResponse (+3 more)

### Community 21 - "CatalogResource"
Cohesion: 0.17
Nodes (7): CatalogResource, CatalogInfo, CatalogProduct, ListProductsQuery, PaginatedProducts, ProductMessageResponse, SendProductRequest

### Community 22 - "LabelsResource"
Cohesion: 0.16
Nodes (5): LabelsResource, ChatSummary, ListChatsQuery, AddLabelRequest, LabelRecord

### Community 23 - "AutomationResource"
Cohesion: 0.22
Nodes (4): AutomationResource, AutomationRule, CreateAutomationRuleRequest, UpdateAutomationRuleRequest

### Community 24 - "ProfileResource"
Cohesion: 0.20
Nodes (4): ProfileResource, SetProfileNameRequest, SetProfilePictureRequest, SetProfileStatusRequest

### Community 26 - "TemplatesResource"
Cohesion: 0.24
Nodes (4): TemplatesResource, CreateTemplateRequest, TemplateRecord, UpdateTemplateRequest

### Community 28 - "Chapter 4: Messages & Media"
Cohesion: 0.13
Nodes (15): 1. Text Messages, 2. Media Messages (Images, Videos, Documents), 3. Audio & Voice Notes (PTT), 4. Interactive Polls, 5. Message Reactions, Edits & Deletion, 6. Streaming & Downloading Media to Disk, 7. Bulk Message Batches, Adding a Reaction (Emoji) (+7 more)

### Community 29 - "Transport"
Cohesion: 0.12
Nodes (7): AdminResource, AuditResource, MediaResource, MetricsResource, SettingsResource, Transport, MediaConversionStatus

### Community 30 - "HealthResource"
Cohesion: 0.27
Nodes (3): HealthResource, HealthProbeResponse, HealthResponse

### Community 31 - "StatsResource"
Cohesion: 0.28
Nodes (3): StatsResource, MessageStats, SessionStats

### Community 34 - "openwa-rs"
Cohesion: 0.15
Nodes (13): ⚙️ Advanced Configuration & Custom Retries, 🛠 Complete API Domain Directory, 📚 Documentation & Guides, ✨ Features, 📦 Installation, 📄 License, openwa-rs, 🚀 Quick Start (+5 more)

### Community 35 - "types.rs"
Cohesion: 0.15
Nodes (9): EventPayload, SUBSCRIBABLE_EVENTS, WSErrorResponse, WSEventMessage, WSPingRequest, WSPongResponse, WSSubscribedResponse, WSUnsubscribedResponse (+1 more)

### Community 36 - "SearchResource"
Cohesion: 0.33
Nodes (4): SearchResource, SearchMessagesParams, SearchMessagesResponse, SearchResultItem

### Community 37 - "1. Chat Operations"
Cohesion: 0.17
Nodes (12): 1. Chat Operations, 2. Group Administration, 3. Channels (Newsletters), Chapter 5: Chats, Groups & Channels, Creating a Group, Group Settings & Ephemeral Disappearing Messages, Invite Links & Join Codes, Listing Chats with Paging (+4 more)

### Community 39 - "OpenWAError"
Cohesion: 0.08
Nodes (23): OpenWAError, Api, Auth, BadGateway, Config, Conflict, Decoding, Forbidden (+15 more)

### Community 40 - "Chapter 3: Sessions & Phone Pairing"
Cohesion: 0.18
Nodes (11): 1. Session Lifecycle State Machine, 2. Creating a Session, 3. Phone Pairing Workflows, 4. Session Operations, 5. Setting Presence & Availability, Chapter 3: Sessions & Phone Pairing, Listing Sessions, Method A: Pairing via QR Code (+3 more)

### Community 41 - "2. WhatsApp Status (Stories)"
Cohesion: 0.18
Nodes (11): 1. Contact Verification & Profiles, 2. WhatsApp Status (Stories), 3. WhatsApp Business Labels, Attaching and Detaching Labels to Customer Chats, Chapter 6: Contacts, Status Stories & Labels, Checking if a Phone Number is Registered on WhatsApp, Fetching Contact Profiles & Avatars, Managing Labels (+3 more)

### Community 42 - "test"
Cohesion: 0.09
Nodes (22): env, CARGO_TERM_COLOR, jobs, test, rust, name, on, pull_request (+14 more)

### Community 43 - "deserialize"
Cohesion: 0.15
Nodes (5): AuditLogEntry, AuditLogsQuery, LabelChat, UpsertLabelRequest, SystemSettings

### Community 44 - "lib.rs"
Cohesion: 0.24
Nodes (6): OpenWAApiError, OpenWARateLimitError, parse_error_body(), WEBHOOK_EVENTS, WebhookHeaders, WebhookSecret

### Community 45 - "Chapter 1: Getting Started"
Cohesion: 0.22
Nodes (9): 1. Prerequisites, 2. Adding the Dependency, 3. Client Initialization, 4. Sending Your First Message, Advanced Builder Initialization, Available Feature Flags, Chapter 1: Getting Started, Next Steps (+1 more)

### Community 46 - "Chapter 7: Webhooks & Security"
Cohesion: 0.22
Nodes (9): 1. Registering Webhooks, 2. Webhook Security: HMAC-SHA256 Signatures, 3. Webhook Server Integrations, 4. Standard Event Types, Chapter 7: Webhooks & Security, Constant-Time Verification, Option A: Turnkey Axum Webhook Extractor (`feature = "axum"`), Option B: Standalone Hyper / Tokio Webhook Server (+1 more)

### Community 48 - "webhook_test.rs"
Cohesion: 0.19
Nodes (7): main(), verify_signature(), WebhookDelivery, test_verify_signature_malformed_header(), test_verify_signature_tampered_payload(), test_verify_signature_valid(), test_verify_signature_wrong_secret()

### Community 50 - "resources/calls.rs"
Cohesion: 0.27
Nodes (3): CallsResource, CallLinkRequest, CallLinkResponse

### Community 51 - "3. Observability & Health Probes"
Cohesion: 0.29
Nodes (7): 1. Scoped API Key Management, 2. Infrastructure & Configuration, 3. Observability & Health Probes, Chapter 10: Administration, Operations & Observability, Kubernetes / Docker Health Checks, Prometheus Metrics, System Stats & Audit Logs

### Community 54 - "Chapter 2: Architecture & Design"
Cohesion: 0.33
Nodes (6): 1. High-Level Architecture, 2. WhatsApp Identifier Path Encoding, 3. Credential Protection & Redirect Fencing, 4. Multi-Engine Abstraction, 5. Global Validation Pipe Strictness, Chapter 2: Architecture & Design

### Community 55 - "Chapter 11: API Reference Matrix"
Cohesion: 0.33
Nodes (6): 1. Sessions (`client.sessions()`), 2. Messages (`client.messages()`), 3. Chats (`client.chats()`), 4. Groups (`client.groups()`), 5. Webhooks, Status, Channels, Contacts & Admin, Chapter 11: API Reference Matrix

### Community 57 - "Chapter 8: Real-Time WebSocket Events"
Cohesion: 0.40
Nodes (5): 1. Enabling the `events` Feature, 2. Basic EventStream Connection, 3. Subscription Scopes & Topic Filters, 4. Resilient Auto-Reconnection: `ReconnectingEventStream`, Chapter 8: Real-Time WebSocket Events

### Community 58 - "Chapter 9: Error Handling & Retry Policies"
Cohesion: 0.40
Nodes (5): 1. Error Taxonomy: `OpenWAError`, 2. WhatsApp Anti-Spam: `SEND_PACING_LIMITED` vs HTTP 429, 3. Method Idempotency Fencing, 4. Customizing the Retry Policy, Chapter 9: Error Handling & Retry Policies

### Community 60 - "WSServerMessage"
Cohesion: 0.29
Nodes (6): WSServerMessage, Error, Event, Pong, Subscribed, Unsubscribed

### Community 65 - "OpenWA Rust SDK Documentation"
Cohesion: 0.50
Nodes (4): 🛠 Compatibility & MSRV, 🧭 Documentation Map, OpenWA Rust SDK Documentation, ⚡ Quick Feature Lookup

## Knowledge Gaps
- **57 isolated node(s):** `openwa`, `Timeout`, `Transport`, `Serialization`, `Decoding` (+52 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 325 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **18 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `OpenWAError` connect `OpenWAError` to `transport.rs`, `new_features_test.rs`, `ChatsResource`, `PluginsResource`, `StatusResource`, `GroupsResource`, `InfraResource`, `IntegrationResource`, `SessionsResource`, `ContactsResource`, `MessagesResource`, `WebhooksResource`, `MessageResponse`, `OpenWAClient`, `ChannelsResource`, `message.rs`, `AuthKeysResource`, `CatalogResource`, `LabelsResource`, `AutomationResource`, `ProfileResource`, `EventStream`, `TemplatesResource`, `ReconnectingEventStream`, `Transport`, `HealthResource`, `StatsResource`, `SearchResource`, `types/mod.rs`, `deserialize`, `lib.rs`, `PollBuilder`, `events/client.rs`, `resources/calls.rs`, `SendTextRequest`, `error_test.rs`, `interactive_poll.rs`, `.request`, `SendAudioRequest`, `.send_template`?**
  _High betweenness centrality (0.428) - this node is a cross-community bridge._
- **Are the 180 inferred relationships involving `encode_path_segment()` (e.g. with `.delete()` and `.get()`) actually correct?**
  _`encode_path_segment()` has 180 INFERRED edges - model-reasoned connections that need verification._
- **What connects `openwa`, `Timeout`, `Transport` to the rest of the system?**
  _57 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `transport.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.08097165991902834 - nodes in this community are weakly interconnected._
- **Why does `encode_path_segment()` connect `ContactsResource` to `transport.rs`, `new_features_test.rs`, `ChatsResource`, `PluginsResource`, `StatusResource`, `GroupsResource`, `IntegrationResource`, `SessionsResource`, `MessagesResource`, `WebhooksResource`, `MessageResponse`, `ChannelsResource`, `message.rs`, `AuthKeysResource`, `CatalogResource`, `LabelsResource`, `AutomationResource`, `ProfileResource`, `TemplatesResource`, `Transport`, `StatsResource`, `types/mod.rs`, `OpenWAError`, `PollBuilder`, `resources/calls.rs`, `SendTextRequest`, `interactive_poll.rs`, `SendAudioRequest`, `.send_template`?**
  _High betweenness centrality (0.111) - this node is a cross-community bridge._
- **Are the 58 inferred relationships involving `SuccessResult` (e.g. with `.delete()` and `.revoke()`) actually correct?**
  _`SuccessResult` has 58 INFERRED edges - model-reasoned connections that need verification._
- **Should `src/webhook.rs` be split into smaller, more focused modules?**
  _Cohesion score 0.0735632183908046 - nodes in this community are weakly interconnected._