# pad-team-14-tamagotchi-go

Common Public Repository (CPR) for Team 14 — **Topic 2: Tamagotchi Go** (FAF.PAD21.1, Autumn 2026).

A distributed system of 8 microservices letting players raise, battle, and trade virtual pets ("Tamagotchis") across independently developed client apps ("packages") sharing one backend.



## Bug Hunt: for testers

Lab Extra ("Bounty Hunt"): everything you need to run our system, test it and
report a bug, in one place. The rest of this README is the full reference.

### 1. Run the system

You need Docker (Docker Desktop on Windows/macOS) and nothing else: every
service runs from its published Docker Hub image.

```bash
git clone https://github.com/IsStephy/pad-team-14-tamagotchi-go.git
cd pad-team-14-tamagotchi-go
cp .env.example .env          # its placeholders already run the stack locally
docker compose up -d
docker compose ps             # wait until every container says (healthy)
```

**Quirks worth knowing:**
- **It is a big stack:** 61 services, **73 containers** with the replicas,
  including 1 primary + 2 replicas for every PostgreSQL database and 3 cache
  nodes. Give Docker plenty of memory, and expect the first start to take a
  few minutes while the images download and the databases initialise.
- **`.env.example` runs as it is.** Each placeholder is read by both sides
  that need it (a service and its database, a caller and the service it
  calls), so the stack works without changing anything. If you replace
  values:
  - **every `SERVICE_KEY_*` must stay different.** User Management tells
    the calling service apart by its key, so two services with the same
    key are refused ("this service may not call this method");
  - **values inside URLs** (database and Redis passwords) must be URL-safe:
    generate them with `openssl rand -hex 16`.

  `.env.example` explains every variable.
- **The stack needs `172.29.14.0/24` free** for its `redis-replication`
  network. If `docker compose up -d` stops with `failed to create network
  ..._redis-replication: ... networks have overlapping IPv4`, another Docker
  network already uses `172.29.x` (`docker network ls`, then
  `docker network inspect <name>`). Either remove it (`docker network rm
  <name>`) or move this network: set `REDIS_REPLICATION_NET=10.214.14` (any
  free `/24`, first three octets only) in your `.env` and run
  `docker compose up -d` again. Every Redis node and Sentinel address follows
  that variable.
- **Start from a clean state** if an earlier run left old data:
  `docker compose down -v` deletes every database volume.
- **Image versions:** every image in [`docker-compose.yml`](docker-compose.yml)
  is pinned to an exact version (see [Docker Hub Images](#docker-hub-images)).
  Run `docker compose pull` after pulling a new commit, and **put those
  versions in your bug report**: `docker compose images` lists them.

| What | Where |
|---|---|
| Gateway (every player request goes through it; its own endpoints are in [Gateway](#gateway)) | `http://localhost:8080` |
| Message Broker | `http://localhost:8090` |
| Grafana dashboards | `http://localhost:3000`, user `admin`, password `GRAFANA_ADMIN_PASSWORD` from `.env` |
| Swagger UI of a service | `/docs` on that service; every endpoint is also described under [Communication Contract](#communication-contract) |

### 2. Test it

[`collections/`](collections) holds one Postman collection per service (see
[API Collections](#api-collections)). Import them, then set the collection
variables that hold keys (`gatewayKey`, `brokerKey`, `guildServiceKey`, ...)
to the matching values in your `.env`. Each collection registers its own test players through the
gateway, and every run uses new ids, so you can run them as often as you like.

### 3. Download the logs

Attach logs to every bug report. Two ways to get them:

- **Gateway `GET /logs`**: every service's logs from Loki, one JSON object
  per line. It needs the broker's admin key, `BROKER_ADMIN_KEY` from `.env`:

  ```bash
  # One service, the last 15 minutes
  curl -s "http://localhost:8080/logs?service=guild-service&since=15m" -H "X-Admin-Key: <BROKER_ADMIN_KEY>" -o guild.ndjson
  # Everything one request touched, across services (requestId is in every response's X-Request-Id)
  curl -s "http://localhost:8080/logs?requestId=<id>" -H "X-Admin-Key: <BROKER_ADMIN_KEY>" -o request.ndjson
  ```

  Filters: `service`, `level`, `requestId`, `since`, `until`, `limit` (at
  most 24 h and 5,000 lines per download). Tokens are redacted.
- **Grafana** (`http://localhost:3000`) → Explore → Loki, or
  `docker compose logs <service>` for one container.

### 4. Report a bug

Open an issue with the **Bug report** template
([New issue](https://github.com/IsStephy/pad-team-14-tamagotchi-go/issues/new/choose)).
It asks for what the lab requires:
- the scenario you tested;
- exact steps to reproduce it;
- the image versions (`docker compose images`);
- when you tested it, in UTC;
- what you expected and what happened, with Postman screenshots;
- the logs (above), and client code if you used your own client.

One bug per issue, please: search the open issues first, as duplicates don't
count.

### 5. How a ticket moves from open to closed

The person who opened a ticket is the one who closes it. We don't close bug
hunt tickets ourselves.

1. **We assign it and investigate.** The ticket is assigned to the person
   who implemented the service the bug is in. They find the root cause and
   fix it:

   | Bug in | Assign to |
   |---|---|
   | User Management, Battle | `pavelcium23` |
   | Tamagotchi, Notification, ETL / Data Warehouse | `dan1el50` |
   | Map, Monster Raid | `Dackohn` |
   | Guild, Package Registry | `IsStephy` |
   | The shared stack: Gateway, Service Discovery, Message Broker, `docker-compose.yml`, monitoring, the README | anyone on the team; whoever takes it assigns it to themselves |

   A bug that crosses services goes to the owner of the service where the
   root cause turns out to be; reassign it if that changes.
2. **We ship the fix.** The fix is released as a **new image version** on
   Docker Hub, and the compose file on `main` is updated to it.
3. **The fixer comments and hands it back.** Whoever fixed it writes a
   comment on the ticket:
   - what the root cause was and what changed;
   - the **new image version** that contains the fix (e.g.
     `isstephy1/guild-service:v5.3.2`), and a link to the PR;
   - how to check it: `git pull`, then `docker compose pull` and
     `docker compose up -d`, then the reproduction steps again.

   Then they move the ticket to the **test** status on the
   [project board](https://github.com/users/IsStephy/projects/2), if the board
   has one. If it doesn't, the ticket stays **In Progress**, and the comment is
   the signal that it is ready to check.
4. **The reporter validates.** The person who opened the ticket retests with
   the new version:
   - **fixed:** they close the ticket as **completed** ("Close as completed").
   - **still broken:** they comment with what they saw (new logs and
     versions), and the ticket goes back to us.

## Service Boundaries

### User Management Service
Owns the global identity of players: registration, authentication, profiles, friends/enemies, and both currencies (package-local currency and the shared global currency). Authoritative for identity/relationship/currency questions asked by every other service (e.g. "does this user have enough global currency?").

### Battle Service
Owns turn-based PvP combat execution once a match is created. Calculates damage from Tamagotchi level, type advantage, equipped boosts, and current health; tracks battle state/turn. Distributes rewards (global currency, XP, loser's primary Tamagotchi) at battle end. Does **not** own Tamagotchi or user records — only consults them.

### Tamagotchi Service
Owns the globally relevant state of every Tamagotchi: identity, owner, combat type (one of 6 elemental types with an advantage cycle), level, sprite reference, and package-local health stats (hunger, tiredness, happiness, etc. — intentionally *not* normalized across packages). Secondary Tamagotchis are references to existing entries, never new rows.

### Notification Service
Owns asynchronous delivery to clients via Firebase push notifications. Consumes events published by other services (friend request, nearby player, battle request, guild invite, raid started, etc.) and decides how/whether to deliver them. Does not generate the underlying events itself.

### Map Service
Owns each user's latest known geolocation and proximity detection. Shows nearby users on a map (friends/enemies always visible; unknown users become visible within ~6m). Emits proximity events that *suggest* befriending/battling. Does **not** manage battles or notifications directly — only signals opportunities for them.

### Monster Raid Service
Owns cooperative clicker-style guild raids against a shared monster: current HP, participating users, damage dealt, timestamps, raid status/duration. Distributes rewards on kill or handles raid failure on timeout. Consults Tamagotchi combat stats but doesn't own them.

### Guild Service
Owns guild identity, membership, roles (owner/officer/member), and real-time guild chat over WebSockets. Provides the social context for Monster Raids — members join an active raid with their primary Tamagotchi. Uses User Management Service to resolve identity/relationships for invitations.

### Package Registry Service
Owns the registry of client apps ("packages") participating in the ecosystem: package identifier/version/status, associated moderators/admins, and which users belong to which package. Stores each package's local Tamagotchi stat definitions/thresholds (non-normalized) so Battle Service can compute package-specific bonuses without a shared schema. Admins here design/schedule Monster Raids.

### Service Discovery
Infrastructure, not a game service (Lab 3). Knows where every running instance of every service is: instances register on start-up, keep themselves alive with heartbeats and deregister on shutdown; the API Gateway reads the live instances of a service to route to them, so services can run as several instances that are added and removed while the system runs.

## Technologies & Communication Patterns

The team works in **2 languages**, split by repo/member pair:

| Repo | Service | Language / Framework | Sync communication | Async communication |
|---|---|---|---|---|
| `user-management-service` | User Management | **Go** (e.g. Gin/Echo) | REST CRUD (auth, profile, currency checks) | Publishes friend/relationship/currency-change events for other services to consume |
| `battle-service` | Battle | **Go** (e.g. Gin/Echo) | REST to create/query a match; WebSocket pushes live turn/state updates during a match | Publishes battle-end events (reward/XP/currency change, Tamagotchi transfer) for Notification/Tamagotchi/User Management to consume |
| `tamagotchi-service` | Tamagotchi | **Go** (e.g. Gin/Echo) | REST CRUD (create/level/read stats) | Runs its steps of the battle-settlement and raid-rewards sagas; consumes `battle.ended` only with the saga off; publishes none |
| `notification-service` | Notification | **Go** (e.g. Gin/Echo) | REST for device registration only | Purely event-driven: consumes events from every other service and delivers via Firebase push; no service should call it synchronously for delivery |
| `map-service` | Map | **TypeScript** (Node.js 22, Express) | REST for nearby-user queries; WebSocket/streaming for continuous geolocation updates | Emits proximity events (async, fire-and-forget) rather than blocking callers |
| `monster-raid-service` | Monster Raid | **TypeScript** (Node.js 22, Express) | REST for raid queries/attacks (current HP/status) | Publishes raid-complete/raid-failed events for rewards |
| `guild-service` | Guild | **TypeScript** (Node.js, e.g. NestJS/Express) | REST for guild/membership CRUD; WebSocket for Guild Chat (real-time, low-latency) | Publishes invite/raid-join events |
| `package-registry-service` | Package Registry | **TypeScript** (Node.js, e.g. NestJS/Express) | REST for package/moderator/stat-definition CRUD | Publishes raid-config-activated events for Monster Raid Service |

**Why this split:**
- **Go** for User Management, Battle, Tamagotchi, Notification: these are the services with the most structured, relational domain data (accounts, currencies, combat math, stat definitions), and Go's low memory footprint, fast startup, and static typing keep these always-on core services cheap to run while still giving strong compile-time guarantees around combat/currency logic where correctness matters most (e.g. atomic Tamagotchi transfer on battle end). Its built-in goroutine concurrency also handles the event consuming/publishing these services do without extra machinery.
- **TypeScript (Node.js)** for Map, Monster Raid, Guild, Package Registry: these are I/O-heavy, connection-heavy services (constant geolocation streams, guild chat WebSockets, many concurrent raid clicks) where Node's non-blocking event loop and first-class WebSocket support are a natural fit, and where the JSON-shaped, loosely-structured config data (package-specific stat definitions, raid configs) suits a more dynamic language.
- **WebSockets** are used specifically where the interaction is inherently real-time/bidirectional (Battle turn updates, Guild Chat, Monster Raid live damage) — REST elsewhere, since most other operations are simple request/response.
- **Async events** (rather than synchronous calls) are used wherever a service shouldn't block on/depend on the availability of a downstream consumer — most notably Notification Service, and reward/XP distribution after Battle or Monster Raid completes.

## Communication Contract

### Data management strategy

**Database-per-service.** Each of the 8 services owns its own database, matching the ownership boundaries above — no service reaches into another's schema directly. Cross-service data needs are resolved through synchronous REST/WebSocket calls or async events, never shared tables.

| Service | Suggested store | Why |
|---|---|---|
| User Management | PostgreSQL | Relational: accounts, currencies, friend/enemy graph, needs transactional integrity |
| Battle | PostgreSQL (+ in-memory/Redis for live match state) | Match history is relational; active turn state is ephemeral/high-churn |
| Tamagotchi | PostgreSQL | Relational ownership records; package-local stat blobs stored as JSON columns (non-normalized by design) |
| Notification | Redis / lightweight queue store | Ephemeral delivery queue, not long-term source of truth |
| Map | Redis (geospatial) | Frequently-updated key-value/geo lookups, not relational history |
| Monster Raid | PostgreSQL (+ Redis for live HP/damage counters) | Raid definition/results are relational; live damage ticking is high-frequency |
| Guild | PostgreSQL | Relational membership/roles; chat messages can go in the same store or a append-only log |
| Package Registry | PostgreSQL | Relational config data (packages, moderators, stat-definition schemas as JSON) |

All cross-service reads (e.g. Battle Service checking a user's currency) go through that owning service's REST API — never direct DB access.

### Authentication & authorization

> **Status (Lab 2):** enforced at the API Gateway. User Management, Battle, Map, Monster Raid, Guild and Package Registry run this way; the other services follow as they move behind the gateway.

There are two kinds of caller, and they never share credentials:

- **Players** (client apps) carry a **user token** issued at login.
- **Services** calling each other's internal endpoints carry a **service key**. A player token is never accepted there.

Every request — from a client or from another service — goes through the **API Gateway** (port `8080`).

#### User tokens

- **Issued by** User Management's `POST /users/login`: a JWT signed with **RS256**, valid for `JWT_TTL` (default 24 h). Claims: `sub` (the `userId`), `iat` and `exp`. Nothing else — roles are *not* in the token (see below).
- **Sent to the gateway** as `Authorization: Bearer <token>`.
- **Verified by the gateway** against User Management's public key from `GET /.well-known/jwks.json` (fetched once and cached). The gateway then **removes `Authorization`** and forwards the request with:

  | Header | Value |
  |---|---|
  | `X-User-Id` | The token's `sub` — on player requests |
  | `X-Gateway-Key` | The shared `GATEWAY_KEY` — on every forwarded request |

  Any copy of these headers a client sends is dropped, so they can't be forged.
- **Services never verify tokens.** They answer `401` to any request without a valid `X-Gateway-Key` (except `/health` and `/docs`), and take the caller from `X-User-Id`.
- **Identity comes from `X-User-Id`.** Where an endpoint also carries a `userId` (path or body), it must equal it, or the request is rejected (`403`). The `userId` fields stay in the payloads for compatibility.
- **Roles are checked by the service that owns them**, against its own data and the caller: guild roles by Guild Service, admins and package moderators by Package Registry. That's why the token doesn't carry roles, and no role data has to be synchronised between services. Since `POST /admins` itself needs an admin, Package Registry seeds the first admin from configuration (`PACKAGE_REGISTRY_INITIAL_ADMIN_USER_ID` in `.env`).

#### Service keys

Endpoints marked **Service** below are internal: only the listed callers may use them. Since Lab 4, service-to-service calls go through the **Message Broker**, not the gateway: the caller sends its own `X-Service-Key: <key>` (never a player's token) and `X-Broker-Key`, and the callee checks both — the broker key proves the call came through the broker, the service key proves *which* service made it (team decisions, #182). The broker key alone opens nothing but `POST /events` (and, since Lab 5, `POST /saga-steps` for the broker's saga coordinator). Every caller has its own key (`SERVICE_KEY_*` in `.env`, read by both sides; placeholders only in `.env.example`), so one caller's access can be revoked without touching the others, and a key opens only the endpoints that list its service: another service's key gets `403`.

**The gateway forwards no service-to-service call** (gateway v4.2.0, Dackohn/gateway#18). The endpoints that only services call answer `404 {"error": "POST /raids is not available through the gateway"}` there, without reaching the service: `POST /users/{userId}/currency/adjust`, `POST /tamagotchis/{id}/xp`, `POST /tamagotchis/{id}/transfer-owner` and `POST /raids`. A request with only an `X-Service-Key` gets `401` like any request without a token, and the gateway drops any `X-Service-Key` or `X-Broker-Key` a client sends.

#### gRPC between services

Since Lab 4, calls between services can use gRPC instead of REST, through the Message Broker (#170, #173). The `.proto` files live in [`Dackohn/message-broker`](https://github.com/Dackohn/message-broker) under `proto/` (one package per service, `tamagotchigo.<service>.v1`, e.g. `tamagotchigo.user.v1.UserManagement`); each service keeps a copy and its generated code, pinned to a broker commit. `proto/README.md` there has the calls, the error codes and how to generate the code in Go and TypeScript.

- **Ports:** a service serves gRPC on `5008N`, next to its HTTP port `808N` (User Management `50081`), and registers it with Service Discovery as `metadata.grpcPort`. The broker listens on `50051` and forwards each call to a healthy replica's `grpcPort`, with the same load balancing, circuit breaker and reroutes as HTTP (reads only, or a call whose connection was never made).
- **Metadata:** the header names, lower-case: `x-broker-key`, `x-service-key`, `x-request-id`, `x-user-id`. The callee checks the broker key and the caller's service key, exactly as over REST, and answers `PERMISSION_DENIED` otherwise.
- **Errors:** `NOT_FOUND` (404), `INVALID_ARGUMENT` (400), `FAILED_PRECONDITION` (409, e.g. not enough currency), `PERMISSION_DENIED` (401/403), `DEADLINE_EXCEEDED` (504), `UNAVAILABLE` (503/502), `INTERNAL` (500). The last three count for the circuit breaker.
- **Who serves it now:** User Management (`GetUser`, `GetBalance`, `AdjustCurrency`, `GetRelationship`) and Tamagotchi (`GetTamagotchi`, `ListByOwner`, `GetTypeAdvantages`, `AddXp`, `TransferOwner`). Battle calls both over gRPC through the broker (`BATTLE_GRPC_DEPENDENCIES=user-management-service,tamagotchi-service`, the default). Notification serves none: no service calls it, and the broker delivers events only by HTTP (`POST /events`).

#### WebSockets

The gateway negotiates sockets but never relays them, so a long-lived connection doesn't tie it up:

```http
GET /ws/negotiate?path=/map/stream
Authorization: Bearer <token>
```

```json
{ "wsUrl": "ws://localhost:8085/map/stream?ticket=<ticket>" }
```

The client then connects to the service directly. The **ticket** is a JWT the gateway signs with `GATEWAY_KEY` (HS256):

| Claim | Meaning |
|---|---|
| `sub` | The player |
| `path` | The exact socket path it opens, e.g. `/raids/<raidId>/live` |
| `jti` | A unique id: each ticket opens **one** socket |
| `exp` | 60 s; services refuse tickets valid for more than 5 minutes |

The service verifies the signature, expiry and path, remembers used `jti`s until they expire, and then applies its own rules (participant, guild member, …).

**Replicas across machines.** When the gateway runs with `WS_URLS_FROM_DISCOVERY=true` (the main machine's [machines override](#running-across-machines)), the round-robin over all of the service's replicas, the same as HTTP, decides where the socket goes. A replica registered with an address clients can reach (an IP or a dotted host name, not loopback) gets `wsUrl` pointing at its own address, e.g. `ws://192.168.1.21:18701/guilds/<guildId>/chat?ticket=<ticket>`. A replica registered with its container hostname (the main machine's Compose replicas) gets the public URL above, and `ws-proxy` picks one of them. So sockets split like HTTP: 3 Compose replicas plus 1 extra one get them 3:1. The ticket is the same and valid on any replica. Off (the default), nothing changes.

#### Errors

Every error body is `{"error": "..."}`.

| Situation | HTTP | WebSocket |
|---|---|---|
| Token missing, malformed, expired or badly signed (at the gateway); gateway key or service key missing or wrong (at the service) | `401 Unauthorized` | connection closed with `1008` |
| Acting as someone else, or lacking the role | `403 Forbidden` | connection closed with `1008` |
| Concurrent task limit reached | `503 Service Unavailable` + `Retry-After` | connection closed with `1013` |
| A service this request needs has its circuit breaker open (see below) | `503 Service Unavailable` | — |
| Task timeout — the request, or a service it depends on, took too long | `504 Gateway Timeout` | — |

#### Circuit breaker

Every service that calls another one (Battle, Guild, Package Registry,
Tamagotchi, Map, Monster Raid) keeps **one breaker per target**, so
one failing service never pauses calls to the others. The rule is the same
everywhere:

- **Trips at 3 errors to the same target within the caller's request timeout
  × 3.5**: 10 s → 35 s for the gateway, 8 s → 28 s, 5 s → 17.5 s.
- **Errors** are timeouts, refused or broken connections and `5xx` answers. A
  `4xx` is not: the target answered, the request was wrong. A call abandoned
  because your own caller went away is not either.

| State | Calls to the target | Moves on when |
|---|---|---|
| Closed | go through; errors are counted over the window | the threshold is reached → open |
| Open | fail at once, without reaching the target; the request that needed it answers `503` | the cooldown has passed → half-open |
| Half-open | one trial call goes through, the others still fail at once | the trial succeeds → closed; it fails → open |

Each service reads `CIRCUIT_BREAKER_THRESHOLD` (`3`), the window and the
cooldown (both default to the window above) from its environment, with its
own unit (`_MS` or `_SECONDS`) and prefix in [`.env.example`](.env.example).

**Logs.** Every change of state is one line in the team log format. Tripping
is an `ERROR` naming the caller, target, endpoint, error count, window and
last error; half-open and closed are logged too:

```json
{"time":"2026-10-28T14:02:03.112Z","level":"ERROR","service":"gateway","msg":"circuit breaker tripped: calls to the service are paused","caller":"gateway","target":"tamagotchi-service","endpoint":"GET /types/advantages","errors":3,"windowSeconds":35.0,"threshold":3,"cooldownSeconds":35.0,"lastError":"tamagotchi-service is unreachable","requestId":"c41a…"}
```

**Try it:** stop a service (`docker compose stop tamagotchi-service`) and
send 3 requests to a service that needs it (e.g. a battle). They fail with
`502` or `504` and the third trips the caller's breaker. The 4th answers `503`
at once. Start the service again, and the first request after the cooldown
closes the breaker.

**Removing the failing instance — in the Message Broker (Lab 4, #168).**
Every call and event between services, and every client request too (gateway
v4.2.0), goes through the broker, so the broker keeps the breaker **per
instance**, and one broken replica never takes its healthy siblings down:

- 3 errors (the same definition as above) to the same instance within the
  window (`BROKER_REQUEST_TIMEOUT_SECONDS` × 3.5, 35 s) **remove** it: no more
  messages at once, and deregistered from Service Discovery
  (`DELETE /services/{service}/instances/{instanceId}`). The other replicas
  keep serving, and the failed message is rerouted to one of them when that is
  safe (`BROKER_MAX_REROUTES`).
- A removed replica comes back only by **registering again**: its next
  heartbeat gets `404` and it registers anew, with a newer `registeredAt`.
- No healthy instance left: a request answers `503` + `Retry-After`; an event
  waits in its queue, without using up a delivery attempt, until one is back.
- gRPC calls count too: `UNAVAILABLE`, `DEADLINE_EXCEEDED` and `INTERNAL`.
- The broker's `GET /health` shows each instance's breaker under
  `circuitBreakers`, and every removal is logged as an `ERROR` with the
  target, instance, URL, endpoint, error count and window:

```json
{"time":"2026-11-10T16:16:02.540Z","level":"ERROR","service":"message-broker","msg":"circuit breaker tripped: instance removed","requestId":"e07b…","caller":"message-broker","target":"user-management-service","instance":"5f4bb89d4b73","url":"http://5f4bb89d4b73:8081","endpoint":"GET /users/u1","errors":3,"windowSeconds":35.0,"threshold":3,"lastError":"status 503"}
```

The gateway has no breaker or replica removal of its own any more (v4.2.0,
Dackohn/gateway#18). Each service's own breakers stay per target service, in
front of the broker.

**Try it:** `docker kill` one replica of a 3-replica service (it can't
deregister itself) and send requests that reach it through the broker: its 3
turns fail and are rerouted, it is removed and deregistered at once (not after
the 30 s TTL), and every request after that goes to the other two.

Reference implementations: the broker's `app/breaker.py` (Python) and Battle's
`internal/clients/httpx/breaker.go` (Go).

#### Access per endpoint

| Access | Meaning |
|---|---|
| **Public** | No credentials |
| **Player** | Any valid user token |
| **Player (self)** | Valid user token whose `sub` is the user in the path/body (the actor) |
| **Player + role** | Valid user token, and the role shown, checked by the owning service |
| **Service** | Service key of one of the listed callers; user tokens are rejected |

| Service | Endpoint | Access |
|---|---|---|
| User Management | `POST /users/register` | Public |
| | `POST /users/login` | Public |
| | `GET /.well-known/jwks.json` | Public |
| | `GET /users/{userId}` | Player, or **Service** — Battle (both players exist), Guild (an invited member), Package Registry (a registered player) |
| | `PATCH /users/{userId}` | Player (self) |
| | `DELETE /users/{userId}` | Player (self) |
| | `GET /users/{userId}/currency` | Player (self), or **Service** — Battle (the stakes) |
| | `POST /users/{userId}/currency/adjust` | **Service** — Battle, Monster Raid (rewards); not routed by the gateway |
| | `POST /users/{userId}/friends/{targetId}` | Player (self) |
| | `GET /users/{userId}/friends` | Player (self) |
| | `DELETE /users/{userId}/friends/{targetId}` | Player (self) |
| | `POST /users/{userId}/enemies/{targetId}` | Player (self) |
| | `DELETE /users/{userId}/enemies/{targetId}` | Player (self) |
| | `PUT /users/{userId}/relationship/{targetId}` | Player (self) |
| | `GET /users/{userId}/relationship/{targetId}` | Player (self), or **Service** — Map, Battle, Guild |
| | `POST /events` | **Message Broker** only (`X-Broker-Key`); not routed by the gateway |
| | `POST /saga-steps` | **Message Broker** only (`X-Broker-Key`, its saga coordinator); not routed by the gateway |
| Battle | `POST /battles` | Player (self — `player1Id`) |
| | `GET /battles` | Player |
| | `GET /battles/reference` | Public in the service; the gateway asks for a token |
| | `DELETE /battles/{battleId}` | Player (any signed-in player, no participant check) |
| | `POST /battles/challenge` | Player (self — the challenger) |
| | `POST /battles/{battleId}/accept` | Player (self — the challenged player) |
| | `GET /battles/{battleId}` | Player |
| | `POST /battles/{battleId}/action` | Player (self — a participant) |
| | `WS /battles/{battleId}/live` | Player — gateway ticket |
| | `POST /saga-steps` | **Message Broker** only (`X-Broker-Key`, its saga coordinator); not routed by the gateway |
| Tamagotchi | `GET /types/advantages` | Public |
| | `POST /tamagotchis` | Player (self — the owner) |
| | `GET /tamagotchis/{id}` | Player, or **Service** — Monster Raid (ownership and attack power on raid joins), Battle (combat stats and equipped boosts) |
| | `GET /users/{userId}/tamagotchis` | Player, or **Service** — Battle (the player's Tamagotchis for a battle) |
| | `PATCH /users/{userId}/tamagotchis/{id}/set-primary` | Player (self — the owner) |
| | `PATCH /tamagotchis/{id}/stats` | Player (self — the owner) |
| | `POST /tamagotchis/{id}/xp` | **Service** — Battle; not routed by the gateway |
| | `POST /tamagotchis/{id}/transfer-owner` | **Service** — Battle; not routed by the gateway |
| | `POST /events` | **Message Broker** only (`X-Broker-Key`); not routed by the gateway |
| | `POST /saga-steps` | **Message Broker** only (`X-Broker-Key`, its saga coordinator); not routed by the gateway |
| Notification | `POST /notifications/register-device` | Player (self) |
| | `GET /notifications/{userId}` | Player (self) |
| | `PATCH /notifications/{id}/read` | Player (self — the recipient) |
| | `POST /events` | **Message Broker** only (`X-Broker-Key`); not routed by the gateway |
| Map | `POST /map/location` | Player (self) |
| | `GET /map/nearby/{userId}` | Player (self) — locations are private |
| | `WS /map/stream` | Player (self) — gateway ticket; every frame's `userId` must be the ticket's player |
| Monster Raid | `POST /raids` | **Service** — Package Registry; not routed by the gateway |
| | `POST /raids/{raidId}/join` | Player (self) + member of the raid's guild |
| | `POST /raids/{raidId}/attack` | Player (self — a participant) |
| | `GET /raids/{raidId}` | Player |
| | `WS /raids/{raidId}/live` | Player — a participant of the raid, gateway ticket |
| Guild | `GET /guilds/search` | Player |
| | `POST /guilds` | Player (self — the owner) |
| | `POST /guilds/{guildId}/join` | Player (self) |
| | `POST /guilds/{guildId}/members` | Player + role: owner or officer (`invitedBy` = `sub`) |
| | `DELETE /guilds/{guildId}/members/{userId}` | Player (self) to leave; Player + role: owner or officer to remove others |
| | `GET /users/{userId}/guilds` | Player |
| | `GET /guilds/{guildId}` | Player, or **Service** — Monster Raid (checks raid joiners' membership) |
| | `PATCH /guilds/{guildId}/members/{userId}/role` | Player + role: owner |
| | `WS /guilds/{guildId}/chat` | Player + role: member of the guild (`authorId` = `sub`) |
| Package Registry | `GET /packages` | Public — needed before registering |
| | `GET /packages/{packageId}` | Public |
| | `POST /packages` | Player + role: admin |
| | `PUT /packages/{packageId}/stat-definitions` | Player + role: moderator of that package, or admin |
| | `POST /packages/{packageId}/users` | Player (self) |
| | `POST /packages/{packageId}/moderators` | Player + role: moderator of that package, or admin |
| | `POST /admins` | Player + role: admin |
| | `POST /raid-configs` | Player + role: admin |
| | `POST /raid-configs/{id}/activate` | Player + role: admin |
| | `POST /raid-configs/{id}/deactivate` | Player + role: admin |
| | `POST /raid-configs/{id}/cancel` | Player + role: admin |
| | `POST /saga-steps` | **Message Broker** only (`X-Broker-Key`, its saga coordinator); not routed by the gateway |
| Every service | `GET /health`, `/docs` | Public |

### Endpoints

Each field below is annotated with its type (`string`, `int`, `float`, `bool`, `object`, `array<T>`, ISO 8601 timestamp, etc.).

#### User Management Service (`user-battle`, Go)

**Register a Player**

`POST` `/users/register` — Description: Creates a new player account. Payload:

```json
{
  "username": "string",
  "password": "string",
  "email": "string",
  "packageId": "string"
}
```

Success Response (201 Created):

```json
{
  "userId": "string",
  "username": "string",
  "email": "string"
}
```

**Login**

`POST` `/users/login` — Description: Authenticates a player and returns a user token: an RS256-signed JWT whose `sub` is the `userId`, expiring after `JWT_TTL`. Clients send it as `Authorization: Bearer <token>` (see [Authentication & authorization](#authentication--authorization)). Payload:

```json
{
  "username": "string",
  "password": "string"
}
```

Success Response (200 OK):

```json
{
  "token": "string",
  "userId": "string"
}
```

**Token Signing Keys**

`GET` `/.well-known/jwks.json` — Description: Publishes the public key(s) user tokens are signed with, in standard JWKS format, so every other service can verify tokens locally without the signing secret. Public; safe to cache.

Success Response (200 OK):

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "string",
      "use": "sig",
      "alg": "RS256",
      "n": "string",
      "e": "string"
    }
  ]
}
```

**Get Player**

`GET` `/users/{userId}` — Description: Retrieves a player's profile. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
{
  "userId": "string",
  "username": "string",
  "email": "string",
  "profile": "string",
  "packageId": "string",
  "level": "int",
  "xp": "int"
}
```

**Update Player**

`PATCH` `/users/{userId}` — Description: Changes the player's own profile data. Send only the fields you want to change; unknown fields are rejected. Payload:

```json
{
  "profile": "string (optional)",
  "email": "string (optional, a valid email)",
  "level": "int (optional, 1 or more)",
  "xp": "int (optional, 0 or more)"
}
```

Success Response (200 OK): the updated player, same fields as **Get Player**.

Errors: `400` (unknown field or a value out of range), `404` (no such player), `409` (the email is taken by another player).

**Delete Player**

`DELETE` `/users/{userId}` — Description: Deletes the player's own account, together with their balance and relationships.

Success Response: `204 No Content`. `404` if the player does not exist.

**Get Currency Balance**

`GET` `/users/{userId}/currency` — Description: Retrieves a player's local and global currency balances.

Success Response (200 OK):

```json
{
  "localCurrency": "int",
  "globalCurrency": "int"
}
```

**Adjust Currency**

`POST` `/users/{userId}/currency/adjust` — Description: Applies a currency delta (positive or negative) to a player. `idempotencyKey` is required for adjustments originating from async events (`BattleEnded`, `RaidCompleted`) — those events may be redelivered at least once, and a repeated key must no-op rather than reapplying the delta, or a redelivered reward event double-pays a player. Payload:

```json
{
  "globalCurrencyDelta": "int",
  "localCurrencyDelta": "int",
  "reason": "string",
  "idempotencyKey": "string"
}
```

Success Response (200 OK):

```json
{
  "localCurrency": "int",
  "globalCurrency": "int"
}
```

**Send Friend Request**

`POST` `/users/{userId}/friends/{targetId}` — Description: Sends or accepts a friend request between two players.

Success Response (200 OK):

```json
{
  "status": "string (enum: pending, friends)"
}
```

**List Friends**

`GET` `/users/{userId}/friends` — Description: Lists a player's friends.

Success Response (200 OK):

```json
[
  {
    "userId": "string",
    "username": "string",
    "status": "string"
  }
]
```

**Get Relationship**

`GET` `/users/{userId}/relationship/{targetId}` — Description: Returns the relationship between two players. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
{
  "relationship": "string (enum: friend, enemy, none)"
}
```

**Remove Relationship**

`DELETE` `/users/{userId}/friends/{targetId}` — Description: Cancels a pending friend request, or ends an existing friendship. Previously the only friend-related mutation was additive (pending → friends); this closes the gap where a request could never be rejected or reversed.

Success Response: `204 No Content`. After it, `GET /users/{userId}/relationship/{targetId}` answers `none`.

**Mark as Enemy**

`POST` `/users/{userId}/enemies/{targetId}` — Description: Marks another player as an enemy (e.g. after a proximity-suggested battle, or a manual block). Required so that Map Service's "friends/enemies always visible" rule has an `enemy` state to actually visualize — previously only `friend` had a write path.

Success Response (200 OK):

```json
{
  "relationship": "string (enum: enemy)"
}
```

**Remove an Enemy**

`DELETE` `/users/{userId}/enemies/{targetId}` — Description: Takes the enemy mark off again. Works like **Remove Relationship**: `204 No Content`, and the relationship reads `none` afterwards.

**Set Relationship**

`PUT` `/users/{userId}/relationship/{targetId}` — Description: Sets the relationship to a given status in one call, instead of using the friend or enemy routes. Payload:

```json
{
  "status": "string (enum: friend, enemy, pending)"
}
```

Success Response (200 OK):

```json
{
  "relationship": "string (enum: friend, enemy, pending)"
}
```

`400` for any other status, or when `userId` and `targetId` are the same player.

**Events published** (Message Broker topics, see [Topics](#topics)). `userId` is always the player the event is for, the one Notification pushes to:

| Topic | Payload |
|---|---|
| `user.friend_request_received` | `{userId, fromUserId, targetId, username}`: `userId` (= `targetId`) received the request; `fromUserId` sent it and `username` is the sender's |
| `user.friend_request_accepted` | `{userId, friendId}` |
| `user.currency_changed` | `{userId, localCurrency, globalCurrency, reason}` |

**Events received** at `POST /events` (Message Broker only), each `messageId` handled once (table `processed_events`):

| Topic | What User Management does | Idempotency key |
|---|---|---|
| `battle.ended` | pays `rewardCurrency` to `winnerId`, charges `loserCurrencyPenalty` to `loserId` (global currency) | `battle-ended:<battleId>:winner`, `battle-ended:<battleId>:loser` |
| `raid.completed` | pays each `rewards[].currency` to its `userId` (global currency) | `raid:<raidId>:<userId>`, the key Monster Raid pays with directly |

The keys are the ones Battle and Monster Raid use when they pay directly, so a payment made both ways counts once. With the sagas on, the event a saga pays is no longer consumed (`SETTLEMENT_BY_SAGA=true` for `battle.ended`, `RAID_REWARDS_BY_SAGA=true` for `raid.completed`; both off in the image, **both on in the stack**), so nothing is paid twice.

**Saga Steps**

`POST` `/saga-steps` — Description: Runs (`action: do`) or undoes (`action: compensate`) one of User Management's money steps of a long-running saga, for the Message Broker's saga coordinator only (`X-Broker-Key` alone, like `POST /events`). See [Saga flows and their compensations](#saga-flows-and-their-compensations). Payload:

```json
{
  "sagaId": "string",
  "saga": "string (enum: battle-settlement, raid-rewards)",
  "step": "string (enum: charge-loser, pay-winner, pay-raid-rewards)",
  "action": "string (enum: do, compensate)",
  "payload": "object (per step, below)"
}
```

| `saga` / `step` | `payload` | `do` | `compensate` |
|---|---|---|---|
| `battle-settlement` / `charge-loser` | `{battleId, winnerId, loserId, rewardCurrency, loserCurrencyPenalty}` (the names `battle.ended` uses) | `-loserCurrencyPenalty` from `loserId` (global currency); a loser who can't cover it, or no longer exists, is **not charged** (`charged: 0`) and the saga goes on | gives back what was charged |
| `battle-settlement` / `pay-winner` | as above | `+rewardCurrency` to `winnerId`; a winner who no longer exists: `409` | takes back what the winner **still holds**, never below zero; the rest is logged as a shortfall |
| `raid-rewards` / `pay-raid-rewards` | `{raidId, rewards: [{userId, currency}]}` (other fields ignored) | each `+currency`; a player listed twice is paid the sum, a player who no longer exists is skipped | takes each reward back, as above |

Success Response (200 OK):

```json
{
  "result": "object (charge-loser: {userId, charged, skipped?}; pay-winner: {userId, paid}; pay-raid-rewards: {paid: [{userId, paid}], total, skipped?}; compensate: what was given or taken back)"
}
```

- **Repeats change nothing:** every step is recorded (`saga_steps`, by `sagaId` + `step`) in the same transaction as its balance change, and a repeated `do` or `compensate` answers the first result.
- **A `compensate` can come before its `do`:** the step is recorded as cancelled, and the late `do` answers `409` and changes nothing.
- `409`: the step can't be done (the saga undoes the ones before it); `422`: a call this service can't make sense of; `503` + `Retry-After`: the database is failing over (the coordinator tries again).

**gRPC** (`tamagotchigo.user.v1.UserManagement`, through the broker at `message-broker:50051`): `GetUser`, `GetBalance`, `AdjustCurrency`, `GetRelationship`, with the same rules and callers as the REST endpoints above, on each replica's `GRPC_PORT` (`50081`). See [gRPC between services](#grpc-between-services).

#### Battle Service (`user-battle`, Go)

**Create a Battle**

`POST` `/battles` — Description: Creates a battle in one call, with both teams submitted at once (the direct alternative to **Challenge a Player** + **Accept a Challenge**, where the second player confirms). `X-User-Id` has to be `player1Id`. Payload:

```json
{
  "player1Id": "string",
  "player2Id": "string",
  "primaryTamagotchiId": "string",
  "secondaryTamagotchiId": "string (optional)",
  "primaryType": "string",
  "primaryLevel": "int",
  "secondaryType": "string",
  "secondaryLevel": "int",
  "boosts": "array<string>",
  "opponent": {
    "primaryTamagotchiId": "string",
    "primaryType": "string",
    "primaryLevel": "int",
    "boosts": "array<string>"
  }
}
```

Success Response (201 Created, with a `Location` header): the battle, same fields as **Get Battle**. The battle starts `in_progress`.

**List Battles**

`GET` `/battles` — Description: Lists battles, newest first. Query parameters: `userId` (battles of that player), `status` (`in_progress` or `finished`, anything else is `400`), `limit` (default 50, at most 200) and `offset`. Read through the shared cache like **Get Battle**: the `X-Cache` header says `hit`, `miss` or `off`.

Success Response (200 OK): an array of battles, same fields as **Get Battle**.

**Delete a Battle**

`DELETE` `/battles/{battleId}` — Description: Removes a battle. Any signed-in player can call it, the service does not check that the caller took part in the battle. Success Response: `204 No Content`; `404` for an unknown battle.

**Battle Reference**

`GET` `/battles/reference` — Description: The ids the battle engine applies, for building a team and a battle request.

Success Response (200 OK):

```json
{
  "types": "array<string>",
  "typesSource": "string",
  "boosts": "array<string>",
  "maxBoostsPerPlayer": "int",
  "actions": "array<string>"
}
```

**Challenge a Player**

`POST` `/battles/challenge` — Description: Challenges another player to a PvP battle, submitting the challenger's own team. Previously `POST /battles` only had room for one shared team selection even though each player picks their own primary/secondary Tamagotchi and boosts — this two-step challenge/accept flow gives both sides a place to submit their team. `boosts` references Tamagotchi Service's per-Tamagotchi `equippedBoosts` (see the Tamagotchi Service section) — Battle Service resolves them by ID, it doesn't own boost data itself. Payload:

```json
{
  "challengerId": "string",
  "targetId": "string",
  "primaryTamagotchiId": "string",
  "secondaryTamagotchiId": "string",
  "boosts": "array<string>"
}
```

Success Response (201 Created):

```json
{
  "battleId": "string",
  "status": "string (enum: pending_acceptance)"
}
```

**Accept a Challenge**

`POST` `/battles/{battleId}/accept` — Description: Submits the challenged player's own team, finalizing both sides and starting the battle. Payload:

```json
{
  "primaryTamagotchiId": "string",
  "secondaryTamagotchiId": "string",
  "boosts": "array<string>"
}
```

Success Response (200 OK):

```json
{
  "battleId": "string",
  "status": "string (enum: in_progress)"
}
```

**Get Battle**

`GET` `/battles/{battleId}` — Description: Retrieves the current state of a battle. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
{
  "battleId": "string",
  "state": "string",
  "currentTurn": "int",
  "healthP1": "int",
  "healthP2": "int",
  "settlement": "string (enum: settling, settled, settlement_failed; absent until the battle is finished)"
}
```

`settlement` is where a finished battle's money, XP and transfer stand: `settled` once they are applied, `settling` while the settlement saga runs, `settlement_failed` when a step failed and the saga undid the others (the outcome stands, its consequences were cancelled).

> **Type advantage & package bonuses:** damage calculation resolves type advantage via Tamagotchi Service's `GET /types/advantages` (canonical source, see the Tamagotchi Service section — Battle Service must not hardcode its own copy of the advantage cycle) and package-specific stat bonuses via Package Registry's stat definitions. If a Tamagotchi has a stat with no matching definition in Package Registry (e.g. an incompletely-configured package), that stat contributes **zero bonus** rather than failing the battle.

**Submit Battle Action**

`POST` `/battles/{battleId}/action` — Description: Submits a turn action for a battle. Payload:

```json
{
  "userId": "string",
  "action": "string",
  "targetMoveId": "string"
}
```

Success Response (200 OK):

```json
{
  "battleId": "string",
  "state": "string",
  "log": "array<string>"
}
```

**Live Battle Updates**

`WS` `/battles/{battleId}/live` — Description: Server pushes live turn/state updates for a battle. The URL comes from the gateway's WebSocket negotiation, with a one-time ticket for this path; a bad, expired, reused or wrong-path ticket, or an unknown battle, is closed with `1008`. The first frame is the battle as it is now; `payload` has the shape of `GET /battles/{battleId}`. After `battle_end` the socket closes with `1000`.

Server push message:

```json
{
  "type": "string (enum: turn_update, battle_end)",
  "payload": "object"
}
```

**Battle Ended (internal event)**

Not client-facing — published on `battle.ended` when a battle ends, consumed by Notification/Tamagotchi/User Management services. Each consumer must treat this idempotently keyed by `battleId` (e.g. via the `idempotencyKey` on Tamagotchi/User Management writes it triggers) — at-least-once delivery means a consumer can see the same `BattleEnded` event more than once, and reapplying it would double-grant rewards or double-transfer ownership.

```json
{
  "battleId": "string",
  "winnerId": "string",
  "loserId": "string",
  "rewardCurrency": "int",
  "rewardXp": "int",
  "transferredTamagotchiId": "string",
  "primaryXp": "int",
  "secondaryXp": "int",
  "loserCurrencyPenalty": "int",
  "loserXp": "int",
  "winnerPrimaryTamagotchiId": "string",
  "winnerSecondaryTamagotchiId": "string (may be empty)"
}
```

`rewardXp` is split 60/40: `primaryXp` to `winnerPrimaryTamagotchiId`, `secondaryXp` to `winnerSecondaryTamagotchiId`. `loserXp` is not awarded. The settlement and its keys, which Battle uses when it applies them itself and every consumer must reuse:

| What | Applied by | Idempotency key |
|---|---|---|
| `rewardCurrency` to `winnerId` | User Management, from the event (Battle itself without the broker) | `battle-ended:<battleId>:winner` |
| `loserCurrencyPenalty` from `loserId` | User Management, from the event (Battle itself without the broker) | `battle-ended:<battleId>:loser` |
| `primaryXp` to `winnerPrimaryTamagotchiId` | Tamagotchi, from the event (`BATTLE_TAMAGOTCHI_BY_EVENT=true`, the default; Battle itself with `false` or without the broker) | `battle-ended:<battleId>:primary` |
| `secondaryXp` to `winnerSecondaryTamagotchiId` | as above | `battle-ended:<battleId>:secondary` |
| `transferredTamagotchiId` to `winnerId` | as above | `battle-ended:<battleId>` |

**Battle Request Received (internal event)** — on `battle.request_received` when a player is challenged; Notification pushes it to `userId`, the challenged player:

```json
{ "battleId": "string", "challengerId": "string", "targetId": "string", "userId": "string (= targetId)" }
```

**Tamagotchi Captured (internal event)** — on `battle.tamagotchi_captured` when the loser's primary Tamagotchi changes hands; Notification pushes it to `userId`, the player who lost it:

```json
{ "battleId": "string", "tamagotchiId": "string", "fromUserId": "string", "toUserId": "string", "userId": "string (= fromUserId)" }
```

Each event's `messageId` is a UUIDv5 of the topic and its key (`battle-ended:<battleId>`, `battle-request:<battleId>`), so a republish is dropped as a duplicate.

**Saga Steps**

`POST` `/saga-steps` — Description: Runs (`action: do`) or undoes (`action: compensate`) Battle's steps of the `battle-settlement` saga, for the Message Broker's saga coordinator only (`X-Broker-Key` alone, like `POST /events`). With `SETTLEMENT_BY_SAGA=true` (off in the image, on in the stack), a battle that ends stores its outcome with `settlement: settling` and starts the saga `battle:<battleId>`; `battle.ended` is then published only once the saga has completed. See [Saga flows and their compensations](#saga-flows-and-their-compensations). Payload:

```json
{
  "sagaId": "string (battle:<battleId>)",
  "saga": "string (enum: battle-settlement)",
  "step": "string (enum: record-result, mark-settled)",
  "action": "string (enum: do, compensate)",
  "payload": "object ({battleId, winnerId, loserId, rewardCurrency, loserCurrencyPenalty, rewardXp, loserXp, winnerPrimaryTamagotchiId, primaryXp, winnerSecondaryTamagotchiId, secondaryXp, transferredTamagotchiId}, plus results)"
}
```

| `step` | `do` | `compensate` |
|---|---|---|
| `record-result` | checks the battle is finished and its settlement wasn't cancelled (`409` otherwise) | `settlement` → `settlement_failed` |
| `mark-settled` | `settling` → `settled`, then publishes `battle.ended` (and `battle.tamagotchi_captured`) | `settlement` → `settlement_failed` |

Success Response (200 OK):

```json
{
  "result": "object ({battleId, settlement}; record-result also winnerId, loserId)"
}
```

- **Repeats change nothing:** the battle's `settlement` is the step's memory; a repeated `do` answers the same and publishes the same `messageId`.
- **A late `do` after a compensation** answers `409` and changes nothing, so a step the coordinator gave up on can't settle a battle whose consequences were undone. A `compensate` for a battle that doesn't exist does nothing.

#### Tamagotchi Service (`tamagotchi-notification`, Go)

**Get Type Advantages**

`GET` `/types/advantages` — Description: Returns the canonical six-type elemental advantage cycle. This service owns the definition since it already owns the `type` field on every Tamagotchi — Battle Service consults this endpoint rather than keeping its own independently-maintained copy, so the two can't drift.

Success Response (200 OK):

```json
{
  "cycle": "array<string> (e.g. [\"Flame\", \"Nature\", \"Earth\", \"Electric\", \"Water\", \"Shadow\"])"
}
```

> Interpretation: each type is strong against the next one in the cycle (wrapping around), e.g. Flame → Nature.

**Create Tamagotchi**

`POST` `/tamagotchis` — Description: Creates a new Tamagotchi for a player. Payload:

```json
{
  "ownerId": "string",
  "type": "string",
  "packageId": "string",
  "name": "string"
}
```

Success Response (201 Created):

```json
{
  "tamagotchiId": "string",
  "type": "string",
  "level": "int",
  "stats": "object"
}
```

**Get Tamagotchi**

`GET` `/tamagotchis/{id}` — Description: Retrieves a Tamagotchi's details. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
{
  "tamagotchiId": "string",
  "ownerId": "string",
  "type": "string",
  "level": "int",
  "sprite": "string",
  "packageStats": "object"
}
```

**List Player's Tamagotchis**

`GET` `/users/{userId}/tamagotchis` — Description: Lists all Tamagotchis owned by a player. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
[
  {
    "tamagotchiId": "string",
    "type": "string",
    "level": "int",
    "isPrimary": "bool",
    "equippedBoosts": "array<string>"
  }
]
```

**Set Primary Tamagotchi**

`PATCH` `/users/{userId}/tamagotchis/{id}/set-primary` — Description: Designates a Tamagotchi as the player's primary. Previously `isPrimary` was returned everywhere but never had a write path — a newly-created package starter Tamagotchi defaults to primary at creation time; a Tamagotchi acquired via `transfer-owner` (e.g. won in battle) defaults to **secondary** for its new owner unless this endpoint promotes it. Setting a new primary demotes the previous one to secondary (a player always has exactly one primary).

Success Response (200 OK):

```json
{
  "tamagotchiId": "string",
  "isPrimary": "bool"
}
```

**Update Tamagotchi Stats**

`PATCH` `/tamagotchis/{id}/stats` — Description: Updates a Tamagotchi's package-local stats. `statUpdates` keys must match a `stat_key` already defined for this Tamagotchi's package in Package Registry Service's stat definitions (`PUT /packages/{packageId}/stat-definitions`) — an update for an undefined key should be rejected rather than silently stored, since Battle Service's bonus calculation depends on every stored stat resolving to a known definition. Payload:

```json
{
  "statUpdates": "object"
}
```

Success Response (200 OK):

```json
{
  "tamagotchiId": "string",
  "packageStats": "object"
}
```

**Add XP**

`POST` `/tamagotchis/{id}/xp` — Description: Adds experience points to a Tamagotchi, possibly leveling it up. `idempotencyKey` is optional: a key already used for this award adds nothing and answers `200` with the Tamagotchi as it is, so a retried call never awards twice; a key already used for another Tamagotchi or for a transfer answers `409` and changes nothing. Battle sends `battle-ended:<battleId>:primary` / `:secondary` (see [Battle Ended](#battle-service-user-battle-go)), the keys the `battle.ended` event uses too, so an award made both ways counts once. Payload:

```json
{
  "xpAmount": "int",
  "idempotencyKey": "string (optional, at most 255 characters)"
}
```

Success Response (200 OK):

```json
{
  "tamagotchiId": "string",
  "level": "int",
  "xp": "int"
}
```

**Transfer Ownership**

`POST` `/tamagotchis/{id}/transfer-owner` — Description: Transfers a Tamagotchi to a new owner (e.g. on battle loss). This mutates the existing record's `ownerId` in place — per spec, a Tamagotchi acquired this way is a **reference to the existing entry, never a new row**. The transferred Tamagotchi defaults to `isPrimary: false` for its new owner (use `set-primary` above to promote it). `idempotencyKey` is optional and works as on `xp` above: Battle sends `battle-ended:<battleId>`, so a transfer made both by Battle's call and by the event happens once. Payload:

```json
{
  "newOwnerId": "string",
  "idempotencyKey": "string (optional, at most 255 characters)"
}
```

Success Response (200 OK):

```json
{
  "tamagotchiId": "string",
  "ownerId": "string"
}
```

**Events published:** none.

**Events received** at `POST /events` (Message Broker only), each change applied once, by the same keys as Battle's direct calls (table `idempotency_keys`):

| Topic | What Tamagotchi does | Idempotency key |
|---|---|---|
| `battle.ended` | `primaryXp` to `winnerPrimaryTamagotchiId` | `battle-ended:<battleId>:primary` |
| | `secondaryXp` to `winnerSecondaryTamagotchiId`, when it isn't empty | `battle-ended:<battleId>:secondary` |
| | `transferredTamagotchiId` to `winnerId`, when one was captured | `battle-ended:<battleId>` |

**gRPC** (`tamagotchigo.tamagotchi.v1.TamagotchiService`, through the broker at `message-broker:50051`): `GetTamagotchi`, `ListByOwner`, `GetTypeAdvantages`, `AddXp` and `TransferOwner` (with `idempotency_key`, the same keys as REST's `idempotencyKey`), with the same rules and callers as the REST endpoints above, on each replica's `GRPC_PORT` (`50083`). `GetTamagotchi`'s `package_stats` carries the numeric stats only (`map<string, double>`). See [gRPC between services](#grpc-between-services).

Each change is its own transaction. The answer is the ack: `200 {messageId, applied, duplicates}` once every change is made (a redelivery answers `200` with `applied: 0`); `400` for an event it can't read; `422` when a change can never be made (e.g. a Tamagotchi that doesn't exist; the others are still made); `503` + `Retry-After` when it may work later.

`APPLY_BATTLE_ENDED` (`TAMAGOTCHI_APPLY_BATTLE_ENDED` in `.env`, **`false` in the stack**, since battles are settled by the battle-settlement saga below; it goes back to `true` together with `SETTLEMENT_BY_SAGA=false`). Tamagotchi then no longer subscribes to `battle.ended`, and one still delivered is acked without changes. The saga's steps claim the same keys, so an award or a transfer can't be made both ways even while both are on.

**Saga Steps**

`POST` `/saga-steps` — Description: Runs (`action: do`) or undoes (`action: compensate`) one of Tamagotchi's steps of a long-running saga, for the Message Broker's saga coordinator only (`X-Broker-Key` alone, like `POST /events`). See [Saga flows and their compensations](#saga-flows-and-their-compensations). Payload:

```json
{
  "sagaId": "string (uuid)",
  "saga": "string (enum: battle-settlement, raid-rewards)",
  "step": "string (enum: add-xp, transfer-owner)",
  "action": "string (enum: do, compensate)",
  "payload": "object (per step, below)"
}
```

| `saga` / `step` | `payload` | `do` | `compensate` |
|---|---|---|---|
| `battle-settlement` / `add-xp` | `{battleId, winnerId, winnerPrimaryTamagotchiId, primaryXp, winnerSecondaryTamagotchiId, secondaryXp}` (the names `battle.ended` uses) | XP to each Tamagotchi named, when its XP isn't 0 (keys `battle-ended:<battleId>:primary` / `:secondary`) | removes exactly that XP; the level goes down if it went up |
| `battle-settlement` / `transfer-owner` | `{battleId, winnerId, loserId, transferredTamagotchiId}` | the captured Tamagotchi to `winnerId`, as a secondary (key `battle-ended:<battleId>`); no `transferredTamagotchiId`: nothing to do | back to `loserId`; their primary again only if they haven't chosen another since |
| `raid-rewards` / `add-xp` | `{raidId, rewards: [{userId, xp}]}` (other fields, e.g. `currency`, are ignored) | XP to each player's **primary** Tamagotchi (key `raid-rewards:<raidId>:<userId>`); a player without one is skipped and listed in `result.skipped` | removes each XP given |

Success Response (200 OK), for `do`:

```json
{
  "result": {
    "changed": "array<object> (e.g. {kind: xp, tamagotchiId, ownerId, xpAdded, level, xp} or {kind: transfer, tamagotchiId, previousOwnerId, ownerId})",
    "alreadyApplied": "array<object> (changes already made under the same key, e.g. by battle.ended)",
    "skipped": "array<object> ({userId, xp, reason}: raid players without a primary Tamagotchi)"
  }
}
```

and for `compensate`:

```json
{
  "result": {
    "undone": "array<object>",
    "leftAsIs": "array<object> (a change that can't be undone any more, e.g. the Tamagotchi changed hands again; never a failure)",
    "stepRan": "bool (false: the compensation came before its step)"
  }
}
```

- **Repeats change nothing:** every step is recorded (`saga_steps`, by `sagaId` + `step`) in the same transaction as its changes, and a repeated `do` or `compensate` answers the first result.
- **A `compensate` can come before its `do`:** the step is recorded as cancelled, and the late `do` answers `409` and changes nothing.
- A step that can't make all its changes makes none. A compensation releases the keys its step claimed, so a retried saga (a new `sagaId`) can award again.
- Errors: `409 {"error"}` the step was already compensated, the captured Tamagotchi doesn't belong to `loserId`, or a key already used for another change; `422 {"error"}` an unknown saga or step, an unreadable payload, a required id missing, negative XP, a Tamagotchi that doesn't exist; `503` + `Retry-After` may work later (the coordinator retries); `401` without the broker key.

#### Notification Service (`tamagotchi-notification`, Go)

**Register Device**

`POST` `/notifications/register-device` — Description: Registers a device's Firebase token for push notifications. Payload:

```json
{
  "userId": "string",
  "fcmToken": "string"
}
```

Success Response (200 OK):

```json
{
  "status": "string (enum: registered)"
}
```

**List Notifications**

`GET` `/notifications/{userId}` — Description: Lists a player's notifications. Retained for **30 days**, then evicted — matches the Redis-backed store choice (an ephemeral delivery queue, not a durable long-term history) rather than promising unbounded retention.

Success Response (200 OK):

```json
[
  {
    "id": "string",
    "type": "string",
    "payload": "object",
    "read": "bool",
    "createdAt": "string (ISO 8601 timestamp)"
  }
]
```

**Mark Notification as Read**

`PATCH` `/notifications/{id}/read` — Description: Marks a single notification as read. Previously `read` was returned in every response but had no write path.

Success Response (200 OK):

```json
{
  "id": "string",
  "read": "bool"
}
```

> No public "send" endpoint — notifications are triggered internally by consuming events: `FriendRequestReceived` (User Management), `ProximityDetected` (Map Service — corrected here from `NearbyPlayerDetected`, which didn't match what Map Service actually publishes), `BattleRequestReceived`/`BattleEnded` (Battle Service), `TamagotchiCaptured` (Battle Service, part of `BattleEnded`), `GuildInvitation` (Guild Service), `RaidStarted`/`RaidCompleted`/`RaidFailed` (Monster Raid Service). They arrive on the Message Broker's topics at `POST /events` (see [Topics](#topics)), or on the older Redis channel `notification-events` until every publisher has moved. Each event becomes one notification per player it's for: `BattleEnded` for both `winnerId` and `loserId`, `ProximityDetected` for `userAId` and `userBId`, `RaidCompleted` for every `rewards[].userId`, and every other event for the payload's `userId` (or each id in `userIds`). Every publisher's event payload shape is defined once, in that publishing service's own section — this service should not redefine or assume a shape independently, since duplicated definitions are exactly what drifts. Publishers deliver at-least-once; this service should dedupe by an event id rather than assume exactly-once delivery.

#### Map Service (`map-raid`, TypeScript)

**Update Location**

`POST` `/map/location` — Description: Updates a player's latest known geolocation. A location older than **2 minutes** relative to server time is rejected as stale rather than stored, per the spec's "discard or ignore stale locations" requirement. Payload:

```json
{
  "userId": "string",
  "lat": "float",
  "lng": "float",
  "timestamp": "string (ISO 8601 timestamp)"
}
```

Success Response (200 OK):

```json
{
  "status": "string (enum: updated, rejected_stale)"
}
```

**Get Nearby Users**

`GET` `/map/nearby/{userId}` — Description: Lists users near a given player.

Success Response (200 OK):

```json
[
  {
    "userId": "string",
    "distance": "float",
    "relationship": "string"
  }
]
```

**Stream Location**

`WS` `/map/stream` — Description: Client continuously streams its geolocation over one connection; each frame carries the user it belongs to and gets the same staleness check as `POST /map/location`. The URL comes from the gateway's WebSocket negotiation, with a one-time ticket for `/map/stream`; a frame for anyone but the ticket's player, or a bad ticket, closes the socket with `1008`.

Client message:

```json
{
  "userId": "string",
  "lat": "float",
  "lng": "float",
  "timestamp": "string (ISO 8601 timestamp)"
}
```

Server reply to every frame:

```json
{
  "event": "string (enum: ack, error)",
  "data": { "status": "string (enum: updated, rejected_stale)" }
}
```

**Proximity Detected (event)**

Published when two unrelated users cross the proximity threshold, finalized at **6 meters**. Fired once per user pair per "proximity session" — suppressed on subsequent location updates while the pair remains within range, and re-armed only after they leave range and re-enter, to avoid flooding Notification Service with a duplicate event on every location tick.

```json
{
  "userAId": "string",
  "userBId": "string",
  "distance": "float"
}
```

#### Monster Raid Service (`map-raid`, TypeScript)

**Create Raid (internal)**

`POST` `/raids` — Description: Creates a live raid instance from a Package Registry raid configuration. Called when an admin activates a raid config (`POST /raid-configs/{id}/activate` in Package Registry Service) — previously that endpoint returned a `raidId` with nowhere for it to actually land; this is the entrypoint that closes that gap. Not client-facing. Publishes `RaidStarted {raidId, guildId, userIds}` on success, `userIds` being the guild's members (empty when Guild can't say) (consumed by Notification Service) — previously nothing ever emitted this event despite Notification Service listing it as consumed. Payload:

```json
{
  "configId": "string",
  "guildId": "string",
  "monsterName": "string",
  "maxHp": "int",
  "duration": "int",
  "rewards": "object"
}
```

Success Response (201 Created):

```json
{
  "raidId": "string",
  "monsterHp": "int",
  "status": "string (enum: active)",
  "expiresAt": "string (ISO 8601 timestamp)"
}
```

**Join Raid**

`POST` `/raids/{raidId}/join` — Description: Joins an active raid with a Tamagotchi. A raid is scoped to the guild it was started for (`guildId`, see above); this endpoint verifies the caller is a member of that guild via Guild Service's `GET /guilds/{guildId}` before accepting the join — only *eligible* guild members may contribute, per spec. It also verifies the Tamagotchi via Tamagotchi Service's `GET /tamagotchis/{id}`: it must exist (else 404) and be owned by `userId` (else 403). Its `level` sets the damage each attack deals (level × 2). `idempotencyKey` lets a client safely retry a join after a dropped connection without double-registering as a participant. Payload:

```json
{
  "userId": "string",
  "tamagotchiId": "string",
  "idempotencyKey": "string"
}
```

Success Response (200 OK):

```json
{
  "raidId": "string",
  "participantCount": "int"
}
```

**Attack Raid Monster**

`POST` `/raids/{raidId}/attack` — Description: Deals damage to the shared raid monster. `idempotencyKey` is required — the spec explicitly calls for idempotent operations here so reconnects or duplicated submissions cannot award damage/rewards twice; a repeated key returns the original result instead of applying damage again. Payload:

```json
{
  "userId": "string",
  "idempotencyKey": "string"
}
```

Success Response (200 OK):

```json
{
  "raidId": "string",
  "monsterHp": "int",
  "damageDealt": "int"
}
```

**Get Raid**

`GET` `/raids/{raidId}` — Description: Retrieves the current state of a raid.

Success Response (200 OK):

```json
{
  "raidId": "string",
  "guildId": "string",
  "monsterHp": "int",
  "maxHp": "int",
  "participants": "array<object>",
  "status": "string",
  "expiresAt": "string (ISO 8601 timestamp)"
}
```

**Live Raid (WebSocket)**

`WS` `/raids/{raidId}/live` — Description: Pushes the raid to its participants as it happens. The URL comes from the gateway's WebSocket negotiation, with a one-time ticket for this path. Only participants may watch; anyone else, or a bad ticket, is closed with `1008`.

Messages, in order:

```json
{ "event": "raid", "data": { "raidId": "string", "guildId": "string", "monsterHp": "int", "maxHp": "int", "participants": "array<object>", "status": "active", "expiresAt": "ISO 8601 timestamp" } }
{ "event": "joined", "data": { "raidId": "string", "userId": "string", "participantCount": "int" } }
{ "event": "attack", "data": { "raidId": "string", "userId": "string", "damageDealt": "int", "monsterHp": "int" } }
{ "event": "completed", "data": { "raidId": "string", "rewards": [{ "userId": "string", "currency": "int", "xp": "int" }] } }
{ "event": "failed", "data": { "raidId": "string" } }
```

After `completed` or `failed` the socket is closed (`1000`).

**Raid Completed / Raid Failed (events)**

Published on kill or on timeout. `RaidFailed` names the raid's participants in
`userIds`, so Notification can tell each of them.

```json
{
  "raidId": "string",
  "rewards": [
    {
      "userId": "string",
      "currency": "int",
      "xp": "int"
    }
  ]
}
```

```json
{
  "raidId": "string",
  "userIds": ["string"]
}
```

#### Guild Service (`guild-registry`, TypeScript)

**Guild Service Health**

`GET` `/health` — Description: Liveness check. Used by the Docker Compose healthcheck and handy for confirming a container is up.

Success Response (200 OK):

```json
{
  "status": "string (enum: ok)",
  "service": "string"
}
```

**Search Guilds**

`GET` `/guilds/search` — Description: Searches guilds by name.

Query params:

```json
{
  "query": "string",
  "limit": "int",
  "offset": "int"
}
```

Success Response (200 OK):

```json
[
  {
    "guildId": "string",
    "name": "string",
    "memberCount": "int"
  }
]
```

**Join Guild**

`POST` `/guilds/{guildId}/join` — Description: Lets a player self-join an open guild (no invitation required). Payload:

```json
{
  "userId": "string"
}
```

Success Response (200 OK):

```json
{
  "status": "string (enum: joined)"
}
```

**Create Guild**

`POST` `/guilds` — Description: Creates a new guild. Payload:

```json
{
  "name": "string",
  "ownerId": "string"
}
```

Success Response (201 Created):

```json
{
  "guildId": "string",
  "name": "string"
}
```

**Invite/Add Member**

`POST` `/guilds/{guildId}/members` — Description: Invites or adds a member to a guild. Only the owner or an officer may call this — a plain member inviting someone should be rejected. Publishes `GuildInvitation` (consumed by Notification Service) when the result is `invited`. Payload:

```json
{
  "userId": "string",
  "invitedBy": "string"
}
```

Success Response (200 OK):

```json
{
  "status": "string (enum: invited, joined)"
}
```

**Remove Member**

`DELETE` `/guilds/{guildId}/members/{userId}` — Description: Removes a member from a guild. Two authorization paths share this endpoint: a member removing **themselves** (leaving) is always allowed; removing a **different** member (kicking) requires the caller to be the owner or an officer. Previously there was no removal path at all — membership could only ever grow.

Success Response (200 OK):

```json
{
  "status": "string (enum: removed)"
}
```

**List My Guilds**

`GET` `/users/{userId}/guilds` — Description: Lists the guilds a player belongs to. Previously a player needed to already know their `guildId` to call anything guild-related — this covers the common "show me my guild" case on load. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
[
  {
    "guildId": "string",
    "name": "string",
    "role": "string (enum: owner, officer, member)"
  }
]
```

**Get Guild**

`GET` `/guilds/{guildId}` — Description: Retrieves a guild's details and members. Called by players, and by Monster Raid Service with its own `X-Service-Key` (through the gateway) to check that a raid joiner is a member of the raid's guild — it no longer has the player's token to forward. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
{
  "guildId": "string",
  "name": "string",
  "members": [
    {
      "userId": "string",
      "role": "string (enum: owner, officer, member)"
    }
  ]
}
```

**Update Member Role**

`PATCH` `/guilds/{guildId}/members/{userId}/role` — Description: Updates a guild member's role. Only the **owner** may call this — officers can invite/kick ordinary members but cannot promote/demote, and cannot touch the owner's own role (ownership transfer, if ever needed, should be a separate explicit action, not a side effect of this endpoint). Payload:

```json
{
  "role": "string (enum: owner, officer, member)"
}
```

Success Response (200 OK):

```json
{
  "userId": "string",
  "role": "string"
}
```

**Guild Chat**

`WS` `/guilds/{guildId}/chat` — Description: Bidirectional real-time guild chat.

Message shape (client ↔ server):

```json
{
  "authorId": "string",
  "message": "string",
  "timestamp": "string (ISO 8601 timestamp)"
}
```

> **Guild → Raid joining, resolved:** a member's client calls Monster Raid Service's `POST /raids/{raidId}/join` directly with their own `tamagotchiId` — Guild Service does **not** proxy this call. Eligibility (is this user actually in the raid's guild?) is checked on Monster Raid Service's side, which calls this service's `GET /guilds/{guildId}` to verify membership before accepting a join. See the Monster Raid Service section.

#### Package Registry Service (`guild-registry`, TypeScript)

**Package Registry Service Health**

`GET` `/health` — Description: Liveness check. Used by the Docker Compose healthcheck and handy for confirming a container is up.

Success Response (200 OK):

```json
{
  "status": "string (enum: ok)",
  "service": "string"
}
```

**List Packages**

`GET` `/packages` — Description: Lists all registered packages. Previously there was no discovery endpoint — a caller needed to already know a `packageId`. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
[
  {
    "packageId": "string",
    "name": "string",
    "version": "string",
    "status": "string"
  }
]
```

**Register Package**

`POST` `/packages` — Description: Registers a new client package. Payload:

```json
{
  "name": "string",
  "version": "string",
  "description": "string",
  "moderatorIds": "array<string>"
}
```

Success Response (201 Created):

```json
{
  "packageId": "string",
  "status": "string"
}
```

**Get Package**

`GET` `/packages/{packageId}` — Description: Retrieves a package's details. Lab 5: read through the shared cache; the `X-Cache` response header says where the answer came from: `hit` (the cache), `miss` (the database, now cached) or `off` (cache switched off).

Success Response (200 OK):

```json
{
  "packageId": "string",
  "name": "string",
  "version": "string",
  "status": "string",
  "statDefinitions": "object"
}
```

**Update Stat Definitions**

`PUT` `/packages/{packageId}/stat-definitions` — Description: Updates a package's local Tamagotchi stat definitions. Payload:

```json
{
  "statDefinitions": "object"
}
```

Success Response (200 OK):

```json
{
  "packageId": "string",
  "statDefinitions": "object"
}
```

**Register User to Package**

`POST` `/packages/{packageId}/users` — Description: Registers a player as belonging to a package, and forwards the registration to User Management Service so `GET /users/{userId}` can reflect it too — this service is the source of truth for package membership; User Management's copy is a denormalized read convenience, not a second authority. Payload:

```json
{
  "userId": "string"
}
```

Success Response (200 OK):

```json
{
  "status": "string (enum: registered)"
}
```

**Add Package Moderator**

`POST` `/packages/{packageId}/moderators` — Description: Grants moderator status for a package to an existing user, after the package's already been created. Previously moderators could only be set once, at creation time (`moderatorIds` on Register Package), with no way to add one later. Payload:

```json
{
  "userId": "string"
}
```

Success Response (200 OK):

```json
{
  "userId": "string",
  "status": "string (enum: moderator)"
}
```

**Grant Admin**

`POST` `/admins` — Description: Grants global admin status to a user. Admins are unrelated to package moderators — a moderator manages one package's stat definitions; an admin can design/schedule Monster Raids across the whole ecosystem. Previously there was no path to becoming an admin at all. Payload:

```json
{
  "userId": "string"
}
```

Success Response (200 OK):

```json
{
  "userId": "string",
  "status": "string (enum: admin)"
}
```

**Create Raid Config**

`POST` `/raid-configs` — Description: Creates a new Monster Raid configuration. Payload:

```json
{
  "monsterName": "string",
  "maxHp": "int",
  "duration": "int",
  "rewards": "object",
  "createdByAdminId": "string"
}
```

Success Response (201 Created):

```json
{
  "raidConfigId": "string"
}
```

**Activate Raid Config**

`POST` `/raid-configs/{id}/activate` — Description: Activates a raid configuration. This service authors and schedules the config, but does **not** own live raid execution: Monster Raid Service creates the live raid and owns its `raidId`. **Since Lab 5 (#237) activation is the `raid-activation` saga** ([Raid activation](#raid-activation-package-registry-monster-raid)): Package Registry marks the config `activating` → Monster Raid `create-raid` → Package Registry marks it `active` with the `raidId`; a failed step undoes the finished ones and the config gets back the status it had. The saga is started with `POST /sagas?wait=5s` on the broker. Re-activating a config whose raid is still active returns that raid. Without a broker (a service's standalone stack) it calls Monster Raid's `POST /raids` directly.

Success Response (200 OK), the saga finished within 5 s:

```json
{
  "raidId": "string",
  "status": "string (enum: active)",
  "sagaId": "string (uuid)"
}
```

Accepted (202), the saga is still running (follow it with the broker's `GET /sagas/{sagaId}`):

```json
{
  "sagaId": "string (uuid)",
  "status": "string (enum: activating)"
}
```

`409` when the config is already active, is being activated or was cancelled, or one of Package Registry's steps refused; `502` when Monster Raid's step failed and the saga was undone. Both carry `{error, sagaId, status}`, `status` being the config's status now.

**Deactivate Raid Config**

`POST` `/raid-configs/{id}/deactivate` — Description: Pauses an active raid without ending it definitively — admins can reactivate later. Spec explicitly grants admins "activate, deactivate **or cancel**" but previously only activate existed.

Success Response (200 OK):

```json
{
  "raidId": "string",
  "status": "string (enum: inactive)"
}
```

**Cancel Raid Config**

`POST` `/raid-configs/{id}/cancel` — Description: Permanently cancels a raid config; any live raid instance is force-ended without rewards (distinct from a normal timeout, which still may distribute partial-progress rewards per Monster Raid Service's rules).

Success Response (200 OK):

```json
{
  "raidId": "string",
  "status": "string (enum: cancelled)"
}
```

**Saga Steps**

`POST` `/saga-steps` — Description: Runs (`action: do`) or undoes (`action: compensate`) one of Package Registry's steps of the `raid-activation` saga, for the Message Broker's saga coordinator only (`X-Broker-Key` alone, like `POST /events`). See [Saga flows and their compensations](#saga-flows-and-their-compensations). Payload:

```json
{
  "sagaId": "string",
  "saga": "string (enum: raid-activation)",
  "step": "string (enum: mark-activating, activate)",
  "action": "string (enum: do, compensate)",
  "payload": "object (the saga's payload, plus results by step name)"
}
```

| `step` | `payload` | `do` | `compensate` |
|---|---|---|---|
| `mark-activating` | `{raidConfigId}` | remembers the config's status, sets `activating`; `409` if it is active, activating or cancelled | restores the remembered status, unless a person changed it meanwhile |
| `activate` | `{raidConfigId, results: {"create-raid": {raidId}}}` | `active` with that `raidId`; `409` if the config isn't `activating` any more (e.g. cancelled meanwhile) | back to `activating` with the previous `raidId` |

The saga's payload, which Monster Raid's `create-raid` reads too: `{raidConfigId, configId, guildId, monsterName, maxHp, duration, rewards, previousRaidId}` (the `CreateRaid` fields, plus the config's last raid for re-activation).

Success Response (200 OK): `{"result": {...}}`: what the step did, e.g. `{raidConfigId, status: "activating", previousStatus: "draft"}`. Idempotent per `sagaId` + step: delivered again, it returns its first answer with `alreadyApplied: true`. A compensation that arrives before its step answers `200` and records the step as cancelled; the late step then answers `{skipped: true}`. `422` for a step Package Registry doesn't run.

## Lab 5 Decisions

> **Status: decided and running.** These are the shared choices for Lab 5,
> agreed in #211 and merged in PR #247. Everything described here is in
> `docker-compose.yml` and starts with `docker compose up -d`. They are part
> of the communication contract, so changing one needs a PR with
> **2 approvals**.

### Cache settings and key naming

**What:** commonly read `GET`s and authentication data (sessions, tokens,
user lookups) are cached in **Valkey 8** (`valkey/valkey:8-alpine`).

**Why Valkey:** it is the open-source fork of Redis 7 and speaks the same
protocol, so the clients we already use (`redis` for Node, `go-redis` for Go,
`redis-py` for Python) work unchanged.

**Where:** three shared cache nodes, `cache-1`, `cache-2` and `cache-3`,
used by every service. Each key goes to one node, picked by the
[hash ring](#hash-ring). Sharing three nodes, instead of giving every service
three of its own, keeps the stack at 3 extra containers instead of 24. The key
prefix keeps the services apart.

**Key naming:** `<service>:<entity>:<id>`, all lowercase, `-` inside words:

| Example key | Holds |
|---|---|
| `guild-service:guild:<guildId>` | one guild with its members |
| `guild-service:user-guilds:<userId>` | the guilds a user belongs to |
| `package-registry-service:package:<packageId>` | one package |
| `package-registry-service:packages:v<gen>:<queryHash>` | one page of `GET /packages` (see "Lists" below) |
| `<service>:um-user:<userId>` | a User Management `GetUser` result, cached by the caller |
| `gateway:token:<sha256 of the token>` | a token the gateway has already verified |

**Time to live, per key type:**

| Key type | TTL | Why |
|---|---|---|
| An entity the service owns | 60–120 s | Every write deletes it anyway; the TTL only bounds a missed delete |
| A list or search page | 60 s | Lists change with every write to any of their entities |
| Another service's data (e.g. `um-user`) | 30 s | We never hear when it changes, so the TTL is the only invalidation |
| A verified token | until the token's `exp`, at most 5 min | Never trust a token after it expires; never keep a revoked one long |

**Rules every service follows:**
- **Invalidate on every write, after the database commit.** Deleting before
  the commit lets a read that runs in between put the old row back.
- **Lists:** a write bumps a generation counter
  (`<service>:<entity>s:gen`) instead of deleting every list key. Keys with
  the old generation can no longer be reached, and their TTL removes them. We
  never need `SCAN` across three nodes.
- **A cache that is down never fails a request.** Every cache call has a
  short timeout (about 100 ms). On an error the service reads from its
  database and logs `cache unavailable`. The cache only makes things faster:
  it must never be the reason a request fails.
- **Never cache raw secrets.** Tokens are keyed by their SHA-256, never the
  token itself.
- **Logout:** a token revoked by logout can still pass the gateway for up to
  5 minutes, while it is cached. We accept that. The alternative, User
  Management publishing a `user.logged_out` event that the gateway listens to,
  is new work in two services for a 5-minute window.
- **Metric:** every service adds
  `cache_requests_total{result="hit|miss", node="cache-1|cache-2|cache-3"}`
  to `/metrics`. A hit or a miss is also a log line with the key and the node.

**What each service caches:**

| Service | Cached |
|---|---|
| Guild | `GET /guilds/{guildId}`, `GET /users/{userId}/guilds`, User Management `GetUser` / `GetRelationship` |
| Package Registry | `GET /packages`, `GET /packages/{packageId}`, User Management `GetUser` |
| Tamagotchi | `GET /tamagotchis/{id}` (120 s) and `GET /users/{userId}/tamagotchis` (60 s), REST and gRPC; Package Registry's `GET /packages/{packageId}` (its stat keys, 30 s) |
| Notification | nothing: its data already lives in Redis, so a cache in front of it would add a hop and gain nothing |
| Gateway | verified tokens (#228, #234) |
| User Management | `GetUser` (`user-management-service:user:<userId>`, without the password hash) and `GetRelationship` (`...:relationship:<userId>:<targetId>`), REST and gRPC, 60 s; never balances (#226, #232) |
| Battle | `GET /battles/{battleId}` (60 s) and the pages of `GET /battles` (60 s, under a generation every write bumps); turns, accepts and settlement steps read the database (#226, #232) |
| Map, Monster Raid | *owners to add* |

**Settings** (in each service's `.env.example`, placeholders only):
`CACHE_NODES=cache-1:6379,cache-2:6379,cache-3:6379`, `CACHE_PASSWORD`, and
optional per-type TTLs (`CACHE_TTL_SECONDS`, ...).

### Hash ring

**What:** our own consistent-hash ring, the same algorithm in every service,
not Redis Cluster.

**Why not Redis Cluster:** it shards by 16384 fixed hash slots,
`CRC16(key) mod 16384`, assigned to masters. Adding a node moves whole slots,
and the client must follow `MOVED` redirects. It works, but the grade-7 task
asks us to shard with consistent hashing, and a ring we wrote ourselves is
something we can explain line by line.

**The algorithm** (identical in every language, so a key always maps to the
same node no matter which service computes it):

1. **Hash:** FNV-1a, 32 bit, over the key's UTF-8 bytes, then murmur3's
   `fmix32` finalizer. Both are a few lines in any language, which makes
   them easy to port exactly. `fmix32` is needed because FNV-1a alone
   spreads labels that differ only at the end (`cache-1#0`,
   `cache-1#1`, ...) badly: one node of three got 59% of the keys.
2. **Virtual nodes:** each node is placed on the ring **160 times**, at the
   hashes of `"<node>#0"` … `"<node>#159"`. Without them, 3 points on a
   circle split the keys very unevenly.
3. **Lookup:** a key belongs to the first virtual node whose hash is `>=` the
   key's hash, wrapping around to the first one. It is a binary search over
   the sorted points.
4. **A node that is down stays on the ring.** Its keys become misses, read
   from the database, until it comes back. Removing it would move its keys
   away and then back again.

**Shared code, in `hash-ring/`:** one file per language, which every service
in that language copies. All three are held to the same `test-vectors.json`
(keys, node lists and the node each key must map to), so a copy that passes
picks the same node as every other service:

| Language | File | Services | Written by |
|---|---|---|---|
| TypeScript | `hash-ring/src/hashRing.ts` | Guild, Package Registry, Map, Monster Raid | Stefan (#230) |
| Go | `hash-ring/go/hashring.go` | User Management, Battle, Tamagotchi, Notification | Stefan (#230): one file every Go service copies |
| Python | `hash-ring/python/` | Gateway (its token cache, #234) | Denis |

The research write-up (ring vs `hash mod N` vs Redis Cluster slots, and which
keys move when a node is added or removed) comes with #230.

**Tests the ring must pass:** keys spread evenly over 3 nodes (each node gets
33% ± 5%), and adding a 4th node moves only about 1/4 of the keys, all of
them to the new node.

### Replication

**What:** every PostgreSQL database becomes **1 primary + 2 replicas** with
streaming replication and automatic failover. Services reach it through
**one address that always points at the primary**.

**Setup (option A, voted):** `postgresql-repmgr` nodes with `pgpool` in front:

| Container | Role |
|---|---|
| `<service>-db-0` | starts as the primary |
| `<service>-db-1`, `<service>-db-2` | replicas: repmgr promotes one when the primary stops |
| `<service>-db` | pgpool, the address the service connects to |

- **pgpool keeps the old container name**, so every service's `DB_HOST`
  stays the same and its published port (`543N`) does not change. The
  repmgr nodes publish no ports.
- **`load_balance_mode = off`**: all queries go to the primary. Sending reads
  to replicas would give stale reads right after a write, and it would break
  `LISTEN/NOTIFY` and advisory locks, which only work on the primary.
- **Every service must survive a failover:** the pool reconnects instead of
  crashing, logs it, and a query that failed because the connection dropped is
  retried within the request's deadline. A long-lived connection (e.g. a
  `LISTEN`) needs its own reconnect.

**Why A and not B:** Bitnami withdrew its free images in 2025, but
`bitnamilegacy/postgresql-repmgr:16` and `bitnamilegacy/pgpool:4` still pull.
They are ready-made and configured only by environment variables. They are
frozen, which is fine for a lab, so the versions are pinned (see
[Image tags](#image-tags)). Option B, Patroni + etcd + HAProxy, is the usual
production setup, but it would mean building and maintaining our own
Postgres + Patroni image, plus running etcd.

**Redis stores:** the same idea for every Redis.
- **Master + 2 replicas**, and the service's client connects in
  **Sentinel mode**, so it always finds the current master.
- **3 Sentinels shared by every Redis in the stack** (`redis-sentinel-1..3`),
  each watching all the masters. That is 3 extra containers in total, not 3
  per Redis.
- **Map** (its Redis holds player locations: its data, not a cache),
  **Monster Raid's cache** and **Notification** (its only store) are
  replicated this way. **Battle's cache:** *Pavel to confirm*.
- **No service connects to a fixed Redis node of another service**, because
  after a failover that node can be a read-only replica. Guild drops its
  `NOTIFICATION_EVENTS_REDIS_URL` Pub/Sub fallback: every event already goes
  through the broker.

**Running now: User Management, Battle, Map, Monster Raid, Tamagotchi, Notification, Guild and Package Registry.**

| Store | Containers | Services connect to |
|---|---|---|
| User Management's Postgres | `user-management-service-db-0..2` (repmgr), `user-management-service-db` (pgpool) | `user-management-service-db:5432`, as before |
| Battle's Postgres | `battle-service-db-0..2` (repmgr), `battle-service-db` (pgpool) | `battle-service-db:5432`, as before |
| Battle's Redis | `battle-service-cache`, `-1`, `-2` (`172.29.14.41-.43`) | the master `battle-service-cache`, through the Sentinels |
| Monster Raid's Postgres | `monster-raid-service-db-0..2` (repmgr), `monster-raid-service-db` (pgpool) | `monster-raid-service-db:5432`, as before |
| Guild's Postgres | `guild-service-db-0..2` (repmgr), `guild-service-db` (pgpool) | `guild-service-db:5432`, as before (host port `5437` in the machines override) |
| Package Registry's Postgres | `package-registry-service-db-0..2` (repmgr), `package-registry-service-db` (pgpool) | `package-registry-service-db:5432`, as before (host port `5438`) |
| Monster Raid's Redis | `monster-raid-service-cache`, `-1`, `-2` | the master `monster-raid-service-cache`, through the Sentinels |
| Map's Redis | `map-service-db`, `-1`, `-2` | the master `map-service-db`, through the Sentinels |
| Tamagotchi's Postgres | `tamagotchi-service-db-0..2` (repmgr), `tamagotchi-service-db` (pgpool) | `tamagotchi-service-db:5432`, as before |
| Notification's Redis | `notification-service-db`, `-1`, `-2` (`172.29.14.31-.33`) | the master `notification-service-db`, through the Sentinels |
| shared | `redis-sentinel-1..3` | `REDIS_SENTINELS=redis-sentinel-1:26379,...` |

Three things that bite anyone adding a store:
- **Sentinel watches the nodes by IP**, on the `redis-replication` network
  (`172.29.14.0/24` by default, set by `REDIS_REPLICATION_NET`; the blocks in
  use are listed at the top of `docker-compose.yml`). Watched by name, a stopped container's name stops
  resolving, Sentinel stalls on it (`+tilt`) and never fails over.
- **With `bitnamilegacy/postgresql-repmgr` the app user is not a superuser.** A
  migration that creates a role (`etl_reader`) fails unless an init script,
  run as `postgres` (`POSTGRESQL_INITSCRIPTS_USERNAME`), gives it `CREATEROLE`.
  Init scripts run only when a node's volume is empty.
- **Restarting a repmgr node needs two fixes** (found while testing #220).
  Every service's Postgres nodes have both, through a small `entrypoint`
  wrapper in `docker-compose.yml`: Guild's and Package Registry's first,
  then Monster Raid's (#264), User Management's, Battle's and Tamagotchi's.
  - **A stale PID file.** repmgrd runs as PID 1 and keeps `/tmp/repmgrd.pid`,
    which survives a container restart. After an unclean stop (e.g. Docker
    restarting), the new entrypoint is PID 1 again, repmgrd thinks it is
    already running, and the node restarts forever. Remove only that file
    before the image's entrypoint. (Wiping all of `/tmp` is worse: the image
    keeps state there, and an old primary then came back as a second
    primary.)
  - **A split brain right after a failover.** A node that was primary before
    (`/bitnami/postgresql/lock/master.lock`) asks the others who is primary
    now. Restarted within seconds of a failover, their metadata can still
    name it too, the image can't decide, and starts it as a **second primary
    with old data**. Waiting 30 s first lets the new primary mark it
    inactive, and it rejoins as a replica.

  Tested on a 3-node cluster: an old primary restarted right after a
  failover, killing all 3 nodes after a failover, and a second failover the
  other way. One primary every time, no row lost, no restart loop.

Measured with a request every 250 ms: stopping Monster Raid's Postgres primary
gave about 13 s of errors (`503` + `Retry-After`) before a replica was
promoted; stopping a Redis master about 10 s. A stopped primary or master that
starts again rejoins as a replica.

Tamagotchi and Notification, the same way on the whole stack (a write and a read
every 250 ms to each): stopping Tamagotchi's Postgres primary gave about 9 s of
`503` + `Retry-After: 2` and no `500`, and every acknowledged write was on the
promoted primary and the other replica; stopping Notification's Redis master
cost 1 request of 248 while the Sentinels moved the master. Both collections
pass afterwards.

User Management and Battle (with the Lab 5 release, which answers `503` +
`Retry-After: 2` while their database fails over): with a write and a read every 250 ms against User
Management, stopping its Postgres primary gave **1** failed request of 201
(`503` + `Retry-After: 2`, the one keyless write in flight, which is deliberately
not repeated) and **no failed read**: reads and idempotency-keyed adjustments
are repeated for up to 4 s, so a failover costs no `500`. With the previous
release the same test gave six `500`s. All 200 acknowledged writes were on the
promoted primary and the other replica. Battle served 210 list-and-get pairs
through the same failover with no failed request. Stopping Battle's Redis master:
the Sentinels promoted a replica after 8 s and Battle, which follows the master
through them, was listening for live updates again 3 s later.

**Heads-up:** Tamagotchi's, User Management's and Battle's Postgres start empty,
on new volumes (`<service>-db-{0,1,2}-data`); the old `<service>-db-data` is no
longer used, so a local user or battle starts over. Notification's master and
Battle's Redis keep their volumes and data. Copy the new `TAMAGOTCHI_*`,
`USER_MANAGEMENT_*` and `BATTLE_*` password settings from `.env.example`.

Guild and Package Registry (#220) retry what is safe to retry instead of
failing: a read, or getting a connection, is tried again until 1 s before the
request's deadline; a write that was already sent is not repeated (it may
have been saved) and answers `503` + `Retry-After: 2`. Measured with a read
and a write to each service every 250 ms while **both** primaries were
stopped at once: 230 rounds, Guild 0 errors, Package Registry 1 `503` (the
write in flight, which was indeed not saved). Guild chat's `LISTEN`
connection reconnected by itself about 10 s later. Details: each service's
README, "Database failover (Lab 5)".

To see it:

```bash
# Postgres: who is primary
docker compose exec -u 1001 monster-raid-service-db-1 /opt/bitnami/scripts/postgresql-repmgr/entrypoint.sh   repmgr -f /opt/bitnami/repmgr/conf/repmgr.conf cluster show
docker compose stop monster-raid-service-db-0     # then run cluster show again: db-1 or db-2 is primary
# Redis: the master the Sentinels hand out
docker compose exec redis-sentinel-1 redis-cli -p 26379 sentinel get-master-addr-by-name monster-raid-service-cache
docker compose stop monster-raid-service-cache    # ~10 s later the address is a replica's
docker compose logs monster-raid-service | grep -E "redis master found|database (connection lost|reachable again)"
```

### Data Warehouse

*Owner: Daniel (#214).*

**What:** a separate PostgreSQL 16 database, `data-warehouse` (host port
`5440`, its own volume and health check). The ETL service owns it: it creates
the schema with numbered migrations at start-up, under a lock, like every
other service. Nobody else writes to it.

**Shape:** a small star schema. Dimensions hold the current state of each
thing; facts hold what happened. Each row also has `source_updated_at` (from
the source) and `loaded_at` (when the ETL wrote it).

| Table | Kind | From | Columns |
|---|---|---|---|
| `dim_user` | dimension | User Management `users` + `balances` | `user_id`, `username`, `package_id`, `level`, `xp`, `local_currency`, `global_currency`, `created_at` |
| `dim_tamagotchi` | dimension | Tamagotchi `tamagotchis` | `tamagotchi_id`, `owner_id`, `type`, `package_id`, `name`, `level`, `xp`, `is_primary`, `created_at` |
| `dim_package` | dimension | Package Registry `packages` | `package_id`, `name`, `version`, `status`, `created_at` |
| `dim_raid_config` | dimension | Package Registry `raid_configs` | `raid_config_id`, `guild_id`, `monster_name`, `max_hp`, `duration`, `status`, `raid_id`, `created_at` |
| `dim_guild` | dimension | Guild `guilds` | `guild_id`, `name`, `created_at` |
| `dim_date` | dimension | generated by the migration | `date`, `year`, `month`, `week`, `weekday` |
| `fact_battle` | fact, one row per battle | Battle `battles` | `battle_id`, `player1_id`, `player2_id`, `status`, `winner_id`, `loser_id`, `reward_currency`, `reward_xp`, `transferred_tamagotchi_id`, `turns`, `started_at`, `finished_at` |
| `fact_raid` | fact, one row per raid | Monster Raid `raids` | `raid_id`, `config_id`, `guild_id`, `monster_name`, `max_hp`, `status`, `reward_currency`, `reward_xp`, `created_at`, `expires_at` |
| `fact_raid_participation` | fact, one row per player per raid | Monster Raid `raid_participants` | `raid_id`, `user_id`, `tamagotchi_id`, `damage_dealt`, `joined_at` |
| `fact_currency_change` | fact, one row per ledger entry | User Management `currency_ledger` | `entry_id`, `user_id`, `local_delta`, `global_delta`, `reason`, `created_at` |
| `guild_membership` | snapshot | Guild `guild_members` | `guild_id`, `user_id`, `role`, `joined_at` |
| `package_moderator` | snapshot | Package Registry `package_moderators` | `package_id`, `user_id`, `granted_at` |
| `package_registration` | snapshot | Package Registry `package_users` | `package_id`, `user_id`, `registered_at` |
| `relationship` | snapshot | User Management `relationships` | `user_id`, `target_id`, `status`, `created_at` |

**Left out on purpose:**
- **Credentials and secrets:** `password_hash`, `signing_keys`.
- **Personal data that analytics doesn't need:** `email`.
- **Chat text:** `chat_messages`.
- **Plumbing:** `schema_migrations`, `pgmigrations`, `used_ws_tickets`,
  `idempotency_keys`, `admins`.
- **Battle's per-turn `log` and player snapshots** stay in Battle; the
  warehouse keeps the outcome.
- **Map and Notification:** Map holds live locations that expire after 2
  minutes, and Notification keeps notifications for 30 days as a delivery
  queue. Every event that creates a notification (battles, raids, guild
  invitations) already reaches the warehouse from the service it came from.

**Transform rules:**
- **Ids:** every id is stored as `text`, trimmed and lowercased, so the same
  id matches across sources. Not `uuid`: the sources disagree on types (User
  Management's ids are `uuid`, most others keep them as `text`), and some real
  ids aren't UUIDs at all (package ids like `p1` in `users.package_id` and
  `tamagotchis.package_id`, and some moderator ids), so a `uuid` column would
  reject them.
- **Timestamps:** `timestamptz`, in UTC.
- **Currency:** whole units as `bigint`. Raid `rewards` uses both `coins` and
  `currency` today; both become `reward_currency` (*Denis to confirm which key
  is current*).
- **Battle outcome:** `winner_id`, `loser_id`, `reward_currency`, `reward_xp`
  and `transferred_tamagotchi_id` come from `battles.result`, following the
  `BattleEnded` payload in this README (*Pavel to confirm the JSON keys of
  `result`*). `finished_at` is `updated_at` once the status is `finished`.

**Example queries:**

```sql
-- Top 10 players by battles won
SELECT u.username, count(*) AS wins
FROM fact_battle b JOIN dim_user u ON u.user_id = b.winner_id
WHERE b.status = 'finished'
GROUP BY u.username ORDER BY wins DESC LIMIT 10;

-- Raids per guild, and how many were beaten
SELECT g.name, count(*) AS raids, count(*) FILTER (WHERE r.status = 'completed') AS won
FROM fact_raid r JOIN dim_guild g ON g.guild_id = r.guild_id
GROUP BY g.name ORDER BY raids DESC;

-- Currency created and spent per day, by reason
SELECT date_trunc('day', created_at) AS day, reason, sum(local_delta) AS local, sum(global_delta) AS global
FROM fact_currency_change GROUP BY 1, 2 ORDER BY 1, 2;

-- Tamagotchis per package, with their average level
SELECT p.name, count(*) AS tamagotchis, round(avg(t.level), 1) AS avg_level
FROM dim_tamagotchi t JOIN dim_package p ON p.package_id = t.package_id
GROUP BY p.name ORDER BY tamagotchis DESC;
```

### ETL

*Owner: Daniel (#214).*

**What:** a separate service, `etl-service`, in **Python**. One container,
**one replica**, so a run happens exactly once. It talks only to databases:
nothing calls it in the request path.

**Why a service:**
- **Not a job inside another service:** it would run once per replica, and
  that service would hold read access to every database, which breaks our
  ownership rule.
- **Not a loose script:** nothing would run it on a schedule, and it would
  have no health check, metrics or image.

**Why Python:** the job is mostly SQL (`psycopg`), and the team already has
Python Dockerfiles, CI and logging (the broker, the gateway, Service
Discovery).

**How it runs:**
- **When:** every `ETL_INTERVAL_SECONDS` (default `300`), and on demand with
  `POST /runs`. One run at a time: `POST /runs` during a run answers `409`
  with the running run's id, a scheduled tick during a run is skipped, and a
  PostgreSQL advisory lock in the warehouse stops a second container from
  running in parallel.
- **Extract:** from each source, through its `etl_reader` role and the same
  `<service>-db` address the service uses (pgpool after replication, so it
  follows the primary). It reads the rows changed since the last run:
  `updated_at > watermark - ETL_OVERLAP_SECONDS` (default `60`). The overlap
  catches rows committed late with an older `updated_at`; reading them twice
  is harmless.
- **Transform:** the rules above.
- **Load:** `INSERT ... ON CONFLICT DO UPDATE` on each table's key, so a
  re-run writes the same rows again and never duplicates them. Each source
  table's watermark is stored in the warehouse (`etl_watermarks`) in the same
  transaction as its rows, so a restart continues where it stopped.
- **A source that is down** (for example during a failover) is logged and
  counted, its watermark stays, and the run carries on with the other sources.

**Endpoints:**

| Endpoint | Key | What |
|---|---|---|
| `GET /health` | none | Docker's health check, the blackbox probe |
| `GET /metrics` | none | Prometheus: rows read and written per table, run duration, failed runs |
| `POST /runs` | admin key (`X-Admin-Key`, the team's `ADMIN_KEY`) | starts a run: `202 {runId}`, or `409 {runId}` while one is running |
| `GET /runs/latest` | admin key | the last run: start, end, status, rows per table, errors |

**Logs and monitoring:**
- **Logs:** one JSON log line per run in the team format (`ETL run finished`,
  rows read and written per table, duration, errors).
- **Service Discovery:** it registers there, with no topics, because
  Prometheus takes its targets only from Service Discovery. That is how its
  `/metrics` gets scraped, its `/health` probed, and a Telegram alert sent if
  it goes down.

**Settings** (placeholders in `.env.example`): `ETL_INTERVAL_SECONDS`,
`ETL_OVERLAP_SECONDS`, `DATA_WAREHOUSE_DB_USER` / `_PASSWORD` / `_NAME`, one
`<SERVICE>_ETL_DB_PASSWORD` per source. **Port:** `8091`.

**Image:** `etl-service` on Docker Hub, `v5.x.x` + `latest`, through a release
workflow like everyone's.

### ETL read-only access and `updated_at`

Each owner gives the ETL a way into their databases:

- **A read-only role `etl_reader`** in each database, created by a migration,
  with `SELECT` **only on the tables the warehouse needs** (listed under
  [Data Warehouse](#data-warehouse)). It never gets `INSERT`, `UPDATE`,
  `DELETE` or DDL.
- **Its password is not in the migration**, because migrations are in git.
  The service sets it at startup from `<SERVICE>_ETL_DB_PASSWORD` in `.env`.
  `.env.example` holds a placeholder.
- **An `updated_at timestamptz NOT NULL DEFAULT now()` column** on every table
  loaded incrementally, kept current by a database trigger rather than
  application code, so no write path can forget it.
- **Each service README** lists the tables and columns the ETL reads, and what
  they mean.
- The ETL connects through the same primary address as the service. The role
  replicates with everything else, so it survives a failover.

### Deleted rows

A watermark never sees a deleted row. The rule:
- **Tables where rows are deleted are reloaded in full** on every run, in one
  warehouse transaction (delete that table's rows, insert everything):
  `guild_members`, `package_moderators`, `package_users`, `relationships`.
  They're small, and a reader sees either the old or the new copy, never half.
- **Everything else loads incrementally** by `updated_at`.
- **`currency_ledger` is append-only:** it loads by its `id`, so it needs no
  `updated_at`.
- **No `deleted_rows` table:** it would mean a trigger and a table in every
  database for four small tables.

**What each owner adds** (`updated_at` kept by a trigger, per the section
above), on the tables loaded incrementally:

| Owner | Tables that need `updated_at` | Has it already |
|---|---|---|
| Pavel | `balances` | `users`, `battles` |
| Daniel | — | `tamagotchis` (set by GORM today; Daniel adds the trigger) |
| Denis | `raids`, `raid_participants` (`damage_dealt` changes) | — |
| Stefan | `guilds`, `packages`, `raid_configs` | — |

*Owners to confirm:* that rows are never deleted from the tables marked
incremental (for example a rejected battle request in `battles`). If one is,
that table moves to the full-reload list.

### Saga flows and their compensations

**What:** every flow that changes 2 or more databases runs as a
**long-running saga with the coordinator in the Message Broker** (#236), not
2 Phase Commit (grade 9 replaces grade 8). The coordinator runs the steps in
order. When a step fails or times out, it runs the compensations of the
finished steps **in reverse order**.

**Why sagas and not 2PC:** 2PC holds locks in every database until all of
them vote, and one slow service stalls everyone. A saga commits each step
locally and undoes it with a compensation if a later step fails. The data is
briefly inconsistent, but no service ever blocks another.

**Rules every step follows:**
- **Idempotent, keyed by `sagaId` + step:** a redelivered step or
  compensation returns its stored result and changes nothing twice.
  Delivery is at least once.
- **A compensation can arrive before its step.** This happens when the step
  timed out at the coordinator, the coordinator compensated, and then the
  late step arrived. The service then records the step as cancelled, so the
  late step changes nothing.
- **A compensation cannot fail for business reasons.** It is retried until it
  succeeds, so it must always be allowed (e.g. a refund never checks the
  balance).
- **The step most likely to fail runs as early as possible** (e.g. charging a
  player who may not have enough currency), so fewer steps ever need undoing.

**The coordinator's API** (Denis, #236).

*Running a step:* each service gets **one** endpoint, **`POST /saga-steps`**,
which accepts **the broker key only** (`X-Broker-Key`), like `POST /events`.
The saga's definition already fixes which service runs which step, so
forwarding a caller's service key adds nothing. The body:

```json
{
  "sagaId": "string (uuid)",
  "saga": "string (enum: raid-activation, battle-settlement, raid-rewards)",
  "step": "string",
  "action": "string (enum: do, compensate)",
  "payload": {}
}
```

The service answers:
- `200 {"result": {...}}` when the step succeeded;
- `409` or `422` with `{"error": "..."}` for a business failure, which starts
  the compensations;
- a `5xx` or no answer in time: retried, as below.

*Starting a saga:* the service that starts it calls **`POST /sagas {saga,
payload}`** on the broker, with the broker key:
- by default, the broker answers `202 {sagaId}`;
- with `?wait=5s`, it answers with the final result if the saga finishes in
  time, and `202 {sagaId}` otherwise.

*Timeouts and retries:*
- **Each step:** a **5 s** timeout, and **3 retries** (after 1, 2 and 4 s) on a
  `5xx` or a timeout. After that, the saga compensates.
- **Compensations:** retried until they succeed, backing off up to 30 s.
- **Saga state** is stored in the broker's SQLite on `broker-data`, so a
  broker restart continues a saga where it stopped.

*Following a saga:* **`GET /sagas/{sagaId}`**, with the broker key (so the
starting service can follow its own saga) or the admin key:

```json
{
  "sagaId": "string (uuid)",
  "saga": "string (enum: raid-activation, battle-settlement, raid-rewards)",
  "state": "string (enum: running, completed, compensating, compensated, failed)",
  "startedAt": "string (ISO 8601)",
  "finishedAt": "string (ISO 8601) | null",
  "steps": [
    { "step": "string", "service": "string", "state": "string", "attempts": 1, "error": "string | null" }
  ]
}
```

`GET /sagas?state=&limit=` lists sagas, with the same keys.

#### Raid activation: Package Registry, Monster Raid

`POST /raid-configs/{id}/activate` starts the saga with
`POST /sagas?wait=5s`. It answers `200` with the result when the saga
finishes in time, otherwise `202 {"sagaId"}`.

| # | Service | Step | Compensation |
|---|---|---|---|
| 1 | Package Registry | Remember the config's current status, set it to **`activating`** | Restore the remembered status (`draft` stays `draft`, `inactive` stays `inactive`) |
| 2 | Monster Raid | `create-raid`, which returns the `raidId` | Set that raid to **`cancelled`**: it can't be joined and isn't listed among the active raids |
| 3 | Package Registry | Set the config to `active` and store the `raidId` | — (last step) |

**Re-activation** (#237): if the config's last raid is **still active**,
step 2 is skipped and that raid is returned. If it has **finished or
expired**, a fresh raid is created. So there are no accidental duplicate
raids, and a config can still be used again.

The gRPC `CreateRaid` stays as it is for callers outside sagas, so no proto
change is needed.

**Contract changes:**
- `raid_configs.status` gains `activating`.
- `activate` answers with `sagaId`, or `202`.
- Monster Raid's raid status gains `cancelled`.

#### Battle settlement: Battle, User Management, Tamagotchi

All steps are confirmed and implemented: Tamagotchi's (Daniel), Battle's and
User Management's (Pavel, #238; payloads under each service's **Saga Steps**).
The order below is the broker's `SAGAS` table today; running Tamagotchi's steps
first (agreed on #247) is a change to that table only.

| # | Service | Step | Compensation |
|---|---|---|---|
| 1 | Battle | `record-result`: the result is stored, battle `settling` | Battle `settlement_failed` |
| 2 | User Management | `charge-loser`: `loserCurrencyPenalty` from the loser (key `saga:<sagaId>:charge-loser:<userId>`). A loser who can't cover it is **not charged** (`charged: 0`) and the saga goes on, as before the broker | Give back what was charged (key `...:undo`) |
| 3 | User Management | `pay-winner`: `rewardCurrency` to the winner (key `saga:<sagaId>:pay-winner:<userId>`) | Take back what the winner still holds, never below zero; the rest is logged as a shortfall |
| 4 | Tamagotchi | `add-xp` to the winner's primary Tamagotchi | Remove exactly that XP: this can lower the level, which is the correct undo |
| 5 | Tamagotchi | `transfer-owner` of the captured Tamagotchi, if any | Transfer it back to the previous owner |
| 6 | Battle | `mark-settled`: battle `settled`, then `battle.ended` is published | Battle `settlement_failed` (it may have run) |

**On in the stack:** `SETTLEMENT_BY_SAGA=true` in `.env` (the default) is
passed to Battle (a finished battle starts this saga, `battle:<battleId>`, and
`battle.ended` is published once it has completed) and to User Management (it
stops paying from `battle.ended`), and `TAMAGOTCHI_APPLY_BATTLE_ENDED=false`
stops Tamagotchi applying the event. One key for the two services that pay, so
they can't disagree. To go back: `SETTLEMENT_BY_SAGA=false` and
`TAMAGOTCHI_APPLY_BATTLE_ENDED=true` together.

**No double XP, either way:** Tamagotchi's saga steps claim the keys
`battle.ended` uses (`battle-ended:<battleId>:primary` / `:secondary` /
`battle-ended:<battleId>`), so the event and the saga can't both make a
change, whichever arrives first.

**A step that fails for a moment** (a 5xx, a timeout) is tried again
`SAGA_STEP_RETRIES` times by the broker: **4** in the stack (after 1, 2, 4,
8 s, 15 s in all), longer than a Postgres failover (9-13 s), so a battle that
ends during one is settled once the database is back, instead of being
cancelled. Tamagotchi's step
payloads: [Saga Steps](#tamagotchi-service-tamagotchi-notification-go)
(Tamagotchi Service).

#### Raid rewards: Monster Raid, User Management, Tamagotchi

Monster Raid's and Tamagotchi's steps are confirmed (Denis, Daniel); User
Management's `pay-raid-rewards` is implemented (Pavel, #238).

**On in the stack:** `RAID_REWARDS_BY_SAGA=true` in `.env` (the default) is
passed to both services at once: Monster Raid as `REWARDS_BY_SAGA` (it starts
this saga instead of calling `AdjustCurrency`), User Management as
`RAID_REWARDS_BY_SAGA` (it stops paying from `raid.completed`). One key, so
the two can't disagree and a reward is paid exactly once. `false` goes back to
the direct payment.

| # | Service | Step | Compensation |
|---|---|---|---|
| 1 | Monster Raid | Raid `completed`, rewards `paying` | Rewards `failed` |
| 2 | User Management | `pay-raid-rewards`: each `rewards[].currency` to its `userId` (a player listed twice is paid the sum; a player who no longer exists is skipped) | Take each payment back, never below zero |
| 3 | Tamagotchi | XP to each participant's primary Tamagotchi. A participant without one is skipped and logged, rather than failing the saga and taking everyone's currency back. | Remove that XP |
| 4 | Monster Raid | Rewards `paid` | — (last step) |

- **Who starts it:** Monster Raid, when a raid completes. Rewards go
  `paying` → `paid`.
- **When a step fails:** the compensations run and the rewards end `failed`.
  Monster Raid's existing expiry job retries a failed saga up to **3 times**,
  then leaves it `failed` and visible.
- **What it replaces:** Monster Raid's direct `AdjustCurrency` payment and
  User Management's subscription to `raid.completed`. `raid.completed` stays
  for Notification.
- **While Denis is in there:** Monster Raid adds **`userIds`** to
  `raid.started` and `raid.failed`. Notification rejects those events today
  for lacking it, and they end up in the Dead Letter Channel.

These sagas replace today's fan-out of `battle.ended` and `raid.completed` to
User Management and Tamagotchi. The events stay for Notification.

### Image tags

- Every image we publish in Lab 5 is tagged **`v5.x.x` and `latest`**. Each
  release workflow sets **`LAB: 5`** (in some of our workflows the variable is
  called `MAJOR`).
- **Minor** for a `feat`, **patch** otherwise, as since Lab 2.
- **Third-party images are pinned** to the versions we agreed, so nobody pulls
  something else:
  - `bitnamilegacy/postgresql-repmgr:16` and `bitnamilegacy/pgpool:4`;
  - `valkey/valkey:8-alpine` (cache nodes);
  - `postgres:16-alpine` (warehouse);
  - `redis:7-alpine` (the Redis replicas and the Sentinels).
- **Docker Hub, at the end:** every image has `latest` = the version the
  compose file runs, a description and a link to its repository.

### New ports

Added to [Ports](#ports).

| Component | Host port |
|---|---|
| `data-warehouse` (PostgreSQL 16) | `5440` |
| `etl-service` | `8091` |
| `cache-1`, `cache-2`, `cache-3` (Valkey 8) | `6381`, `6382`, `6383` |
| Database replicas (`<service>-db-0/1/2`) | none: reached inside the stack, and only through `<service>-db` |
| Redis replicas and `redis-sentinel-1..3` | none: reached inside the stack |

## Architecture Diagram

![Architecture Diagram](docs/images/architecture.png)

Every service, the data store it owns, and how requests reach them. The
**API Gateway** is the single entry point for clients. Behind it, the
**Message Broker** carries every request to a service, every
service-to-service call and every event: requests go on the target
service's queue and one replica answers; events go on a topic and every
subscribed service gets a copy. Components drawn **dashed in red** are
the **Lab 5 additions** (see [Lab 5 Decisions](#lab-5-decisions)): they are in
`docker-compose.yml` and run with the rest of the stack.

**Load balancing.** Each service runs as several replicas, and each replica
registers with Service Discovery: its address, its gRPC port and the topics it
wants. The broker reads every service's live instances from Service Discovery
every 5 s and sends each request, gRPC call and event copy to the **least
loaded healthy replica** (fewest messages in flight, taking turns among
equals). A replica that fails is skipped for another one when repeating is
safe, and one that keeps failing is taken out by the broker's circuit breaker
and deregistered. Since gateway v4.2.0 the gateway does no balancing of its
own: it hands every request to the broker. WebSockets are not balanced by the
broker: `/ws/negotiate` returns the service's public address, and `ws-proxy`
hands each socket to one replica (across machines, it can return an extra
replica's own address instead; see [Running across machines](#running-across-machines)).

| | |
|---|---|
| **Dark arrow** | a client request: client → Gateway → Message Broker, which puts it on the owning service's queue for one replica |
| **Amber arrow** | a service-to-service call, through the Message Broker: gRPC on port 50051, or REST at `/services/{service}/…`, carrying the caller's `X-Service-Key` (who calls whom: table below) |
| **Thick blue arrow** | a WebSocket: the Gateway only negotiates it (`GET /ws/negotiate` → URL + one-time ticket), then the client connects to `ws-proxy`, which hands the socket to one replica of the service |
| **Dotted grey arrow** | an event: published on a topic, stored on disk by the broker, and delivered as one copy to every subscribed service (topics and subscribers: [Topics](#topics)); copies that are never acknowledged end in the Dead Letter Channel |
| **Teal arrow** | Service Discovery: every replica registers its address, gRPC port and topics, sends heartbeats and deregisters; Service Discovery checks each one's `/health`, sends alerts to Telegram, and lists every instance for the broker and for Prometheus |
| **Purple arrow** | monitoring: Prometheus scrapes `GET /metrics` on every replica (targets from Service Discovery), the blackbox exporter probes every `/health`, Promtail ships every container's logs to Loki, Grafana shows both, and the Gateway's `GET /logs` downloads them from Loki |
| **Red dashed** | Lab 5 additions, running in the stack: replication and failover of every data store, the shared cache (3 Valkey nodes on a consistent-hash ring), the ETL into the Data Warehouse, and the saga coordinator in the broker |
| **Colour** | which tier a service belongs to; the Gateway is amber, the Message Broker orange, the infrastructure (Service Discovery, `ws-proxy`) teal, monitoring light purple |

**Who calls whom** (the amber arrow), every call through the broker:

| Caller | Calls | Over |
|---|---|---|
| Battle | User Management, Tamagotchi | gRPC |
| Battle | Package Registry | REST |
| Monster Raid | Guild (`GetGuild`), User Management (`AdjustCurrency`) | gRPC |
| Monster Raid | Tamagotchi (`GET /tamagotchis/{id}`) | REST |
| Map | User Management (`GetRelationship`) | gRPC |
| Guild | User Management (`GetUser`, `GetRelationship`) | gRPC |
| Package Registry | Monster Raid (`CreateRaid`), User Management (`GetUser`) | gRPC |
| Tamagotchi | Package Registry | REST |

The three tiers behind the Gateway are the structure worth remembering:

1. **Gameplay** (blue) — Battle, Map, Monster Raid and Guild: what players act in, and the four services with WebSockets.
2. **Game content** (purple) — Tamagotchi and Package Registry: the rules and definitions gameplay reads.
3. **Platform** (green) — User Management and Notification: identity, currency and notifications, which everything leans on.

Each service names its own data store. No service reads another's store
directly; that is what the arrows are for. Notification never calls anyone —
it consumes events and decides what reaches the player.

**Editing the diagram.** The source is
[`docs/images/architecture.mmd`](docs/images/architecture.mmd) (Mermaid), with
its styling in `architecture.config.json`. After changing it, regenerate the PNG
— Docker is all you need:

```bash
docker run --rm -v "$PWD/docs/images:/data" minlag/mermaid-cli   -i /data/architecture.mmd -c /data/architecture.config.json   -o /data/architecture.png -s 3 -b white
```

In Git Bash on Windows, put `MSYS_NO_PATHCONV=1 ` in front of `docker run`:
otherwise Git Bash rewrites `/data` into a Windows path and the input is not
found.


## Cache Sharding with Consistent Hashing

Lab 5 (#230). Every service caches its common reads in three shared cache
nodes, `cache-1`, `cache-2` and `cache-3` (Valkey 8, host ports
`6381`–`6383`). Each key must live on exactly one node, and every service
must agree on which one. This section explains how we choose the node. The
code, its tests and the Go port are in [`hash-ring/`](hash-ring/README.md).

### The problem: `hash mod N`

The obvious way to pick a node is `node = hash(key) mod N`. It spreads keys
evenly, but it breaks when `N` changes. Going from 3 to 4 nodes, a key stays
put only if `hash mod 3` equals `hash mod 4`, which happens for about 1 key in
4. **About 3/4 of the keys move.** Every one of them is suddenly a miss on its
new node, so adding a node empties most of the cache at once, and the
databases take the full load. That is the opposite of what adding a node was
for.

### Consistent hashing

Put the nodes and the keys on the same circle (the "ring"): positions
`0 … 2^32 − 1`, given by the same hash function. A key belongs to the **first
node clockwise** from its position.

```
                 cache-1
            .  '    ●    '  .
         '                     '        key A  → next node clockwise: cache-2
       ●  cache-3         A ×    '
      .                          ●  cache-2
       '                        .
         '      × B          '          key B  → next node clockwise: cache-3
            '  .        .  '
```

- **Adding a node** puts it at a new position. It takes over only the keys
  between its position and the node before it, which is **about 1/(N+1)** of
  them: 1/4 when going from 3 to 4 nodes. All other keys stay where they are.
- **Removing a node** moves only **that node's keys**, each to the next node
  clockwise. Keys on the other nodes are untouched.

### Virtual nodes

With one point per node, three random points split the circle into three arcs
of random length, so one node can own most of the circle. Measured on our
ring with 100 000 keys:

| Points per node | `cache-1` | `cache-2` | `cache-3` |
|---|---|---|---|
| 1 | 34.0% | **5.0%** | **61.0%** |
| 10 | 27.4% | 42.9% | 29.8% |
| 40 | 35.2% | 34.3% | 30.4% |
| **160** (what we use) | 32.5% | 32.4% | 35.1% |

So each node is placed **160 times**, at `hash("cache-1#0")` …
`hash("cache-1#159")`. The many small arcs even out. A side benefit: when a
node is removed, its keys spread over *all* remaining nodes instead of all
landing on one neighbour.

### Which keys move: measured

`npm run stats` in `hash-ring/` (100 000 keys, cache-4 joining 3 nodes):

| Method | Keys that move | Where they go |
|---|---|---|
| `hash mod N` | **75.3%** | everywhere, between all nodes |
| Consistent-hash ring | **25.5%** (ideal 25%) | only to the new node |

The tests check this on every run: 20–30% move, and every moved key goes to
the new node.

### Compared with Redis Cluster's 16384 hash slots

Redis Cluster (and Valkey Cluster) shards differently:
- Every key goes to one of **16384 fixed slots**: `CRC16(key) mod 16384`.
  The number 16384 never changes, so this `mod` never reshuffles keys.
- The cluster keeps a **table of which master owns which slots**. Adding a node
  means *moving whole slots* to it (`CLUSTER ADDSLOTS`, resharding). The keys
  in those slots migrate with them.
- A client that asks the wrong node gets a `MOVED <slot> <node>` redirect, so
  cluster clients keep a copy of the slot table.
- The cluster itself handles failover between a master and its replicas.

| | Our ring | Redis Cluster slots |
|---|---|---|
| Who decides the node | the client, by hashing | the cluster's slot table (the client caches it) |
| Partitions | 160 points per node on a 2^32 circle | 16384 fixed slots |
| Adding a node | automatic: about 1/(N+1) of the keys move to it | an operator moves slots to it |
| Servers | three plain independent Valkey nodes | cluster mode: gossip, redirects, at least 3 masters |
| Multi-key operations | anything on one node | only for keys in the same slot (`{hash tags}`) |

Both avoid the `hash mod N` problem. Redis Cluster does it with a fixed
number of slots plus a table, and consistent hashing does it with a ring.
**Why we chose the ring:** the lab asks for sharding *with consistent
hashing*; plain Valkey nodes are simpler to run than a cluster; and the
whole algorithm is about a hundred lines we wrote ourselves and can explain.

### Our algorithm

The same in every service and both languages, so a key maps to the same node
no matter which service computes it:

1. `hash32(text)` = **FNV-1a 32-bit** over the UTF-8 bytes, then **murmur3's
   `fmix32`** finalizer.
2. Each node gets **160 points**, at `hash32("<node>#<i>")`.
3. Points are sorted by hash; equal hashes by node name.
4. A key belongs to the first point with hash `>=` `hash32(key)`, wrapping
   around to the first point (binary search: 9 comparisons for 480 points).

**Why fmix32:** FNV-1a is short and easy to port, but on its own it spreads
our labels badly. `cache-1#0`, `cache-1#1`, … differ only in their last
characters, and FNV-1a barely changes the high bits for that. With FNV-1a
alone, one node got **59%** of the keys. `fmix32` mixes every input bit into
every output bit, and the split becomes 32 / 32 / 35%.

**A node that is down stays on the ring.** Its keys become cache misses, read
from the database, and the other two nodes keep serving. Removing it would
move its keys elsewhere and then move them back when it returns.

### One algorithm, two languages

- [`hash-ring/src/hashRing.ts`](hash-ring/src/hashRing.ts): Guild, Package
  Registry, Map, Monster Raid.
- [`hash-ring/go/hashring.go`](hash-ring/go/hashring.go): User Management,
  Battle, Tamagotchi, Notification.
- [`hash-ring/test-vectors.json`](hash-ring/test-vectors.json): 213 hashes
  and 852 lookups, generated by the TypeScript ring. The Go port passes all of
  them. Copied into a service, a port that passes the vectors picks the same
  node as every other service.

## Contributing

Workflow rules for Team 14 — Tamagotchi Go (CPR + all submodules follow the same rules).

### Branches

- `main` — always deployable/presentable. Protected: no direct pushes, PRs only.
- `dev` — integration branch. Protected: no direct pushes, PRs only.
- Feature/fix branches, cut from `dev`:
  - `feature/<short-description>` — new functionality (e.g. `feature/battle-turn-endpoint`)
  - `fix/<short-description>` — bug fixes (e.g. `fix/currency-negative-balance`)
  - `chore/<short-description>` — tooling, docs, config (e.g. `chore/update-readme`)

### Pull requests

- Open PRs against `dev` (never directly against `main`).
- Title: short, imperative (e.g. "Add battle damage calculation").
- Description must include:
  - What changed and why
  - Linked issue/task from the GitHub Project, if any
- **At least 1 approval** required before merging (2 for changes touching a shared contract, e.g. `.gitmodules` or endpoint schemas in the CPR README).
- Merge strategy: **merge commit** (no squash, no rebase) — every commit on the branch lands on `dev`/`main` as-is and the merge commit records which PR brought them in, so each commit must follow the commit rules below.
- CI (when set up) must pass before merge.
- Delete the branch after merging.

### Commits

- Use present-tense, imperative messages (e.g. "Add", not "Added"/"Adds").
- Keep commits scoped to one logical change.
- Follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<optional scope>): <description>`
  - `feat` — a new feature (e.g. `feat(battle): add turn action endpoint`)
  - `fix` — a bug fix (e.g. `fix(currency): prevent negative balance on adjust`)
  - `chore` — tooling, config, dependency bumps, non-code maintenance
  - `docs` — documentation only changes (e.g. README, CONTRIBUTING)
  - `refactor` — code change that neither fixes a bug nor adds a feature
  - `test` — adding or correcting tests
  - `perf` — a change that improves performance
  - `ci` — changes to CI configuration/scripts
  - Scope is optional but recommended — typically the service or module name (e.g. `guild`, `tamagotchi`, `map`).

### General

- Never commit `.env` files, credentials, API keys, or `node_modules`/`vendor` (see `.gitignore`).

## Getting Started

> **For team members only.** The service repos behind the submodules are
> private, so the commands below fail with "Repository not found" for anyone
> else. To run or test the system you don't need them: every service runs from
> its Docker Hub image, see [Bug Hunt: for testers](#bug-hunt-for-testers).

Clone the CPR together with all submodules:

```bash
git clone --recurse-submodules https://github.com/IsStephy/pad-team-14-tamagotchi-go.git
cd pad-team-14-tamagotchi-go
```

If you already cloned without `--recurse-submodules`, pull the submodule content separately:

```bash
git submodule update --init --recursive
```

Pull in the latest changes for every submodule later on:

```bash
git submodule update --remote --merge
```

Each submodule is an independent service repo — enter it and follow its own README for language-specific setup/run instructions:

```bash
cd guild-service            # or any other service folder, e.g. battle-service
```


## Running the Services

Each service is an independent submodule with its own database(s) and its own
start-up command. None of them needs another service running — dependencies
that aren't available yet are mocked (see each service's README).

### Ports

Each service claims one host port so the whole system can run side by side.
Claim a free one when you wire up your service and add it here.

| Service | Port |
|---|---|
| User Management | `8081` (not published: replicas reached only through the gateway) |
| Battle | `8082` (the live socket, published by `ws-proxy`; REST only through the gateway) |
| Tamagotchi | `8083`, gRPC `50083` (not published: replicas reached only through the gateway and the broker) |
| Notification | `8084` (not published: replicas reached only through the gateway) |
| Map | `8085` (the location stream and direct calls, published by `ws-proxy`; REST through the gateway) |
| Monster Raid | `8086` (the live raid socket and direct calls, published by `ws-proxy`; REST through the gateway) |
| Guild | `8087` |
| Package Registry | `8088` |
| Gateway | `8080` |
| Service Discovery | `8089` |
| Message Broker | `8090` (HTTP), `50051` (gRPC) |
| Grafana | `3000` |
| Prometheus | `9090` |
| Loki | `3100` (not published: Grafana reads it inside the stack) |
| Data Warehouse (`data-warehouse`, Lab 5; `127.0.0.1` only) | `5440` |
| Cache nodes (`cache-1`, `cache-2`, `cache-3`, Lab 5) | `6381`, `6382`, `6383` |
| ETL (`etl-service`, Lab 5) | `8091` |

### Tamagotchi Service

Go, PostgreSQL 16. Runs as `TAMAGOTCHI_REPLICAS` replicas (default 2), each
registered with Service Discovery under its own address (`http://<hostname>:8083`)
and reached only through the gateway: no host port. The schema is created on
start-up under a lock, so the replicas can start together. On `docker compose stop`
each replica deregisters first, then lets its requests in progress finish.

- **Calls from Battle and Monster Raid** come through the Message Broker, with the
  broker's `X-Broker-Key` and their own `X-Service-Key` (the broker key alone opens
  nothing but `POST /events` and `POST /saga-steps`).
- **`battle.ended`:** with `BROKER_KEY` set and `TAMAGOTCHI_APPLY_BATTLE_ENDED=true`
  (`false` in the stack, see Saga steps below), every replica registers for the topic,
  and the broker hands each event to one replica at `POST /events`. It awards
  `primaryXp` and `secondaryXp` to the winner's Tamagotchis and moves
  `transferredTamagotchiId` to the winner, with Battle's own idempotency keys (see
  [Battle Ended](#battle-service-user-battle-go)), so a redelivered event, or a
  change Battle already made itself, is applied once. It answers `2xx` once every
  change is made; `400` (not an event it can read) and `422` (e.g. a Tamagotchi
  that doesn't exist) end in the broker's Dead Letter Channel after its attempts.
- **Saga steps** (Lab 5): the broker's saga coordinator runs Tamagotchi's steps of
  the battle-settlement and raid-rewards sagas at `POST /saga-steps` (payloads in
  [Saga Steps](#tamagotchi-service-tamagotchi-notification-go)), recorded in the
  `saga_steps` table. `TAMAGOTCHI_APPLY_BATTLE_ENDED=false` (the stack's
  setting) stops applying `battle.ended`: the battle-settlement saga does it.
- **gRPC** on `50083`, registered as `metadata.grpcPort`: the same calls between
  services, with the same keys, limits and errors as REST (see
  [gRPC between services](#grpc-between-services)). With
  `TAMAGOTCHI_GRPC_DEPENDENCIES=package-registry-service` it also reads the stat
  definitions over gRPC, once Package Registry serves gRPC.
- **Cache** (Lab 5): a Tamagotchi, an owner's list and a Package Registry package are
  read through `cache-1..3`, each key on the node the shared hash ring picks
  (`tamagotchi-service:tamagotchi:<id>`, `tamagotchi-service:owner-tamagotchis:<ownerId>`,
  `tamagotchi-service:package:<packageId>`). Every write (REST, gRPC, `battle.ended`, saga
  steps) deletes what it changed after its commit. A node that is down only turns its
  own keys into database reads: no request fails, `cache unavailable` is logged once.
  `TAMAGOTCHI_CACHE_NODES` set empty in `.env` turns it off; the details are in the
  service's README ("Cache").

```bash
docker compose up -d tamagotchi-service
docker compose ps tamagotchi-service             # one line per replica
docker compose exec tamagotchi-service wget -qO- localhost:8083/health
# {"status":"ok","service":"tamagotchi-service","version":"5.1.0",...,
#  "load":{...,"events":{"handled":0,"duplicates":0,"refused":0,"failed":0}}}

# The replicas Service Discovery knows (DISCOVERY_KEY is in .env):
curl -s localhost:8089/services/tamagotchi-service -H "X-Discovery-Key: <DISCOVERY_KEY>"

# The topics and their subscribers (BROKER_KEY is in .env). battle.ended lists
# tamagotchi-service only with TAMAGOTCHI_APPLY_BATTLE_ENDED=true; with the stack's
# default (the saga) only notification-service is listed:
curl -s http://localhost:8090/topics -H "X-Broker-Key: <BROKER_KEY>"

# The cache: the second read is a hit, and where each key lives.
curl -si http://localhost:8080/tamagotchis/<tamagotchi id> -H "Authorization: Bearer <token>" | grep X-Cache
for n in cache-1 cache-2 cache-3; do docker compose exec $n valkey-cli -a "<CACHE_PASSWORD>" --no-auth-warning --scan --pattern 'tamagotchi-service:*'; done

# A gRPC call through the broker, as Battle (grpcurl, from tamagotchi-service/):
grpcurl -plaintext -import-path proto -proto tamagotchigo/tamagotchi/v1/tamagotchi.proto \
  -H "x-broker-key: <BROKER_KEY>" -H "x-service-key: <SERVICE_KEY_BATTLE>" \
  localhost:50051 tamagotchigo.tamagotchi.v1.TamagotchiService/GetTypeAdvantages
docker compose logs message-broker | grep "grpc call"     # delivered / replied

# Publish a battle.ended through the broker, as Battle would: with
# TAMAGOTCHI_APPLY_BATTLE_ENDED=true, 60 XP to the winner's primary Tamagotchi, and
# publishing it again adds nothing (same battleId, same key). With the saga on it
# changes nothing.
curl -X POST http://localhost:8090/topics/battle.ended/messages \
  -H "X-Broker-Key: <BROKER_KEY>" -H "Content-Type: application/json" \
  -d '{"source":"battle-service","payload":{"battleId":"b1","winnerId":"<user id>","loserId":"<user id>","primaryXp":60,"winnerPrimaryTamagotchiId":"<tamagotchi id>"}}'
docker compose logs tamagotchi-service | grep battle.ended

# A saga step, as the broker's coordinator would call it (here through the broker's
# queue for Tamagotchi): 50 XP to a Tamagotchi, then its compensation takes it back.
curl -X POST http://localhost:8090/services/tamagotchi-service/saga-steps \
  -H "X-Broker-Key: <BROKER_KEY>" -H "Content-Type: application/json" \
  -d '{"sagaId":"try-1","saga":"battle-settlement","step":"add-xp","action":"do","payload":{"battleId":"try-saga-1","winnerId":"<user id>","winnerPrimaryTamagotchiId":"<tamagotchi id>","primaryXp":50}}'
curl -X POST http://localhost:8090/services/tamagotchi-service/saga-steps \
  -H "X-Broker-Key: <BROKER_KEY>" -H "Content-Type: application/json" \
  -d '{"sagaId":"try-1","saga":"battle-settlement","step":"add-xp","action":"compensate"}'
docker compose logs tamagotchi-service | grep "saga step"
```

**In the shared stack** players reach it through the gateway (the gateway's
`X-Gateway-Key`, the player in `X-User-Id`), and services through the Message
Broker: Battle (`xp`, `transfer-owner`, and reading `GET /tamagotchis/{id}` and
`GET /users/{userId}/tamagotchis`) and Monster Raid (`GET /tamagotchis/{id}`) by
their `X-Service-Key` (`SERVICE_KEY_BATTLE`, `SERVICE_KEY_MONSTER_RAID`) together
with `X-Broker-Key`. Access per endpoint is in the table above.

Stat updates are checked against the package's stat definitions, which it reads
from Package Registry (`GET /packages/{packageId}`): through the Message Broker
when `TAMAGOTCHI_BROKER_URL` is set (`.env.example` sets
`http://message-broker:8090`), through the gateway otherwise
(`TAMAGOTCHI_PACKAGE_REGISTRY_URL`, `http://gateway:8080` when empty). An
undefined key or an unregistered package is `400`, and Package Registry being
down is `502`.

There is no way around the gateway or the broker from outside the stack any more
(no host port); the service's README shows calls with the gateway's or the
broker's headers for a local `go run`.

**API docs:** every replica serves `GET /docs` (Swagger UI) and `GET /openapi.yaml`
(OpenAPI 3.0, every endpoint and DTO) without a key, like `/health`. In the stack:
`docker compose exec tamagotchi-service wget -qO- localhost:8083/openapi.yaml`;
on its own (the service's compose) the interactive docs are at
<http://localhost:8080/docs>.

**Gateway routes:** `/tamagotchis/**`, `/types/**` and
`/users/{userId}/tamagotchis/**` → Tamagotchi (the gateway matches the last one
before User Management's `/users/**`). `GET /types/advantages` needs no token.
No WebSocket endpoints. `xp`, `transfer-owner`, `POST /events` and `POST /saga-steps`
aren't routed by the gateway.

**Circuit breaker:** that call has its own breaker.
`TAMAGOTCHI_CIRCUIT_BREAKER_THRESHOLD` (3) errors within the request timeout × 3.5
(5 s → 17.5 s) trip it: a stats update then answers `503` with `Retry-After` at once,
without calling Package Registry, until the cooldown (the window) has passed and one
trial call succeeds. Timeouts, refused connections and `5xx` count (also the broker's
`502` / `503` / `504`); an answer such as `404` doesn't. Every change of state is logged (an `ERROR` naming caller, target and
endpoint when it trips), and `/health` shows the breaker under `load.circuitBreakers`.

### Notification Service

Go, Redis 7. Runs as `NOTIFICATION_REPLICAS` replicas (default 2), each
registered with Service Discovery under its own address (`http://<hostname>:8084`)
and reached only through the gateway: no host port. There is no public create
endpoint: notifications come from events, kept for 30 days.

- **From the Message Broker:** with `BROKER_KEY` set, every replica registers for
  the 9 topics Notification subscribes to (see [Topics](#topics)), and the broker
  hands each event to one replica at `POST /events`. The replica answers `2xx`
  only once the notification is stored; `400` (not an event it can use) and `422`
  (the payload names nobody) aren't stored, and the broker retries them until its
  attempts run out.
- **From Redis:** the older channel `notification-events`, which every replica
  receives, stays until every publisher has moved to topics.

Either way each notification is stored once: the replicas claim it in the shared
Redis (`msg:<messageId>:<userId>` for a broker event; the `eventId`, or a
fingerprint of the message, for Redis), as the contract's at-least-once delivery
asks.

```bash
docker compose up -d notification-service
docker compose ps notification-service           # one line per replica
docker compose exec notification-service wget -qO- localhost:8084/health
# {"status":"ok","service":"notification-service","version":"4.0.0",...,"load":{"events":{...,"duplicates":0}}}

# The topics it subscribes to (BROKER_KEY is in .env):
curl -s http://localhost:8090/topics -H "X-Broker-Key: <BROKER_KEY>"

# Publish an event through the broker, as Battle would:
curl -X POST http://localhost:8090/topics/battle.ended/messages \
  -H "X-Broker-Key: <BROKER_KEY>" -H "Content-Type: application/json" \
  -d '{"source":"battle-service","payload":{"battleId":"b1","winnerId":"<user id>","loserId":"<user id>"}}'

# Or the older way, on Redis (password is NOTIFICATION_REDIS_PASSWORD in .env):
docker compose exec notification-service-db sh -c 'redis-cli -a "$REDIS_PASSWORD" --no-auth-warning PUBLISH notification-events "{\"type\":\"BattleEnded\",\"userId\":\"11111111-1111-1111-1111-111111111111\",\"payload\":{\"result\":\"won\"}}"'
```

**In the shared stack** it's reached only through the gateway: every endpoint
except `GET /health` and the API docs needs the gateway's `X-Gateway-Key` and `X-User-Id`, and a
player can only register their own device and read their own notifications.
There is no way around the gateway from outside the stack (no host port).

**API docs:** every replica serves `GET /docs` (Swagger UI) and `GET /openapi.yaml`
(OpenAPI 3.0, every endpoint and DTO) without a key, like `/health`. In the stack:
`docker compose exec notification-service wget -qO- localhost:8084/openapi.yaml`;
on its own (the service's compose) the interactive docs are at
<http://localhost:8080/docs>.

**Gateway routes:** `/notifications/**` → Notification. No WebSocket endpoints
and no outgoing calls; events arrive from the Message Broker at `POST /events`
(only with `X-Broker-Key`) or on the Redis channel `notification-events`, never
through the gateway.

### Map Service

**What it does:** tracks each player's latest location (Redis geospatial),
answers "who is near me?" with distance and friend/enemy/none relationship
(from User Management), streams locations over a WebSocket, and publishes
`ProximityDetected` when two unrelated players come within 6 m.

**In the shared stack** players reach it through the gateway. With the values
in `.env.example`, it calls User Management **over gRPC through the Message
Broker** (`MAP_USER_MANAGEMENT_URL=grpc://message-broker:50051`,
`UserManagement/GetRelationship`) with `SERVICE_KEY_MAP` and the broker's key,
and publishes `map.proximity_detected` on the broker (`MAP_BROKER_URL`). With
both empty it calls User Management through the gateway and only logs its events.

Stream frames are checked like `POST /map/location`: a bad one gets
`{"event":"error","data":{"message":...}}` and the stream stays open.
Latitudes run to ±85.05112878, the most Redis GEO stores.

**Replicas:** the shared stack runs `MAP_REPLICAS` (2), with no published
port: `ws-proxy` publishes `8085` for all of them and hands each socket or
direct call to one replica. Each replica registers with Service Discovery as
`http://<its hostname>:8085` once it is listening, sends a heartbeat every
10 s, registers again if Service Discovery forgot it (`404`), and on `SIGTERM`
deregisters before it stops serving. Any replica can serve any stream: locations and used tickets are in Map's Redis, shared by all of them.

```bash
docker compose ps map-service                    # one line per replica
curl http://localhost:8085/health                  # through ws-proxy: one replica
# {"status":"ok","service":"map-service","version":"3.1.0","instanceId":"3f2a9c1b7d4e",
#  "uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":100}
curl -s localhost:8089/services/map-service -H "X-Discovery-Key: <DISCOVERY_KEY>"
```

`GET /health` stays outside the limits and answers `200` under load; Service
Discovery reads the load from it.

**Logs:** one JSON line per event with `time`, `level`, `service`,
`instanceId` (the replica), `requestId` and `msg`: every request (with the
caller's `callerService`, and the reason for every `4xx`/`5xx`), every outgoing
call and its failures (`target`), sockets opened, refused and closed, events,
circuit breaker changes and the Service Discovery registration
(`registrationId`). `X-Request-Id` from the gateway is kept and passed on in its
own calls. Keys, tokens and tickets are never logged. `MAP_LOG_LEVEL`
(`info`) sets how much.

**Circuit breaker:** one per service it calls (User Management). 3 errors
(`MAP_CIRCUIT_BREAKER_THRESHOLD`) within the request timeout × 3.5
(5 s → 17.5 s) trip it: the request needing that service answers
`503 "<service> is unavailable (circuit open), retry in Ns"` with
`Retry-After`, without calling it, until one trial call after the 30 s
cooldown succeeds. Timeouts, refused connections and `5xx` count; `4xx`
doesn't. Every change is logged (`ERROR` when it trips, naming caller, target
and endpoint).

**On its own** (development, User Management mocked with fixed test data):

```bash
cd map-service
cp .env.example .env        # then set the Redis password and MAP_GATEWAY_KEY
docker compose up -d --build
```

Without the gateway, call it with the gateway's headers yourself
(`X-Gateway-Key`, `X-User-Id`); its own Postman collection does exactly that.
Interactive API docs: <http://localhost:8085/docs>.

### Monster Raid Service

**What it does:** runs cooperative guild raids against a shared monster —
creation (called by Package Registry on activation), joining with your own
Tamagotchi (membership checked with Guild, ownership with Tamagotchi),
idempotent attacks, live HP and hits over a WebSocket, and the reward payout
on a kill or failure when the timer runs out.

**In the shared stack** players reach it through the gateway. With the values
in `.env.example`, it calls everyone through the Message Broker with
`SERVICE_KEY_MONSTER_RAID` and the broker's key: Guild (`GetGuild`) and User
Management (`AdjustCurrency`, raid rewards) **over gRPC**
(`grpc://message-broker:50051`), Tamagotchi over REST until it serves gRPC. It
publishes `raid.started`, `raid.completed` and `raid.failed` on the broker, and
serves `MonsterRaid/CreateRaid` over gRPC on `50086` for Package Registry. With
the broker settings empty it calls the others through the gateway and only logs
its events. `POST /raids` additionally needs Package
Registry's key (`PACKAGE_REGISTRY_MONSTER_RAID_SERVICE_KEY`). The service runs
its versioned database migrations on start-up.


**Replicas:** the shared stack runs `MONSTER_RAID_REPLICAS` (2), with no published
port: `ws-proxy` publishes `8086` for all of them and hands each socket or
direct call to one replica. Each replica registers with Service Discovery as
`http://<its hostname>:8086` once it is listening, sends a heartbeat every
10 s, registers again if Service Discovery forgot it (`404`), and on `SIGTERM`
deregisters before it stops serving. Any replica can serve any live socket: raids are in PostgreSQL and used tickets in Redis, and every change is published on the Redis channel `raid-live`, so each replica pushes it to the sockets connected to it. Expiring raids is safe with several replicas: only the replica whose conditional `UPDATE` wins pays out.

```bash
docker compose ps monster-raid-service                    # one line per replica
curl http://localhost:8086/health                  # through ws-proxy: one replica
# {"status":"ok","service":"monster-raid-service","version":"3.1.0","instanceId":"3f2a9c1b7d4e",
#  "uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":100}
curl -s localhost:8089/services/monster-raid-service -H "X-Discovery-Key: <DISCOVERY_KEY>"
```

`GET /health` stays outside the limits and answers `200` under load; Service
Discovery reads the load from it.

**Logs:** one JSON line per event with `time`, `level`, `service`,
`instanceId` (the replica), `requestId` and `msg`: every request (with the
caller's `callerService`, and the reason for every `4xx`/`5xx`), every outgoing
call and its failures (`target`), sockets opened, refused and closed, events,
circuit breaker changes and the Service Discovery registration
(`registrationId`). `X-Request-Id` from the gateway is kept and passed on in its
own calls. Keys, tokens and tickets are never logged. `MONSTER_RAID_LOG_LEVEL`
(`info`) sets how much.

**Circuit breaker:** one per service it calls (Guild, Tamagotchi, User Management). 3 errors
(`MONSTER_RAID_CIRCUIT_BREAKER_THRESHOLD`) within the request timeout × 3.5
(5 s → 17.5 s) trip it: the request needing that service answers
`503 "<service> is unavailable (circuit open), retry in Ns"` with
`Retry-After`, without calling it, until one trial call after the 30 s
cooldown succeeds. Timeouts, refused connections and `5xx` count; `4xx`
doesn't. Every change is logged (`ERROR` when it trips, naming caller, target
and endpoint).

**On its own** (development, Guild/Tamagotchi/User Management mocked):

```bash
cd monster-raid-service
cp .env.example .env        # then set real passwords and MONSTER_RAID_GATEWAY_KEY
docker compose up -d --build
```

Interactive API docs: <http://localhost:8086/docs>.

In both, `docker compose down` stops the stack and keeps the data;
`docker compose down -v` also deletes it.

### User Management Service

**What it does:** owns player identity — registration, login, profiles, the
friend/enemy graph, and both in-game currencies. This is the service everyone
else asks "who is this user?", "are these two friends?" and "can this user
afford it?".

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) with Compose
v2 (`docker compose version`). Nothing else — no Go toolchain and no local
Postgres; Compose starts the database and the schema is applied on start-up.

**Run it:**

```bash
cd user-management-service
./run.sh
```

It builds the image, starts the service with its database, and waits until the
API answers. When it prints
`user-management-service is running on http://localhost:8081` you are ready:

```bash
curl http://localhost:8081/health
# {"status":"ok","service":"user-management-service","instanceId":"8c41d2e07a5f",
#  "uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":50}
```

| Command | What it does |
|---|---|
| `./run.sh` | Build and start, waiting until healthy |
| `./run.sh stop` | Stop the stack, keeping the database contents |
| `./run.sh clean` | Stop the stack and delete the database volume |
| `./run.sh logs` | Follow the service logs |
| `./run.sh test` | Run the unit tests (needs Go, no database required) |

Set `PORT` to run somewhere else: `PORT=9081 ./run.sh`.

**Gateway routes:** `/users/**` → User Management, except
`/users/{userId}/tamagotchis/**` (Tamagotchi) and `/users/{userId}/guilds/**`
(Guild), which the gateway matches first; `GET /.well-known/jwks.json` →
User Management. `POST /users/register`, `POST /users/login` and the JWKS need
no token. No WebSocket endpoints, and no outgoing calls. The gateway answers
`POST /users/{userId}/currency/adjust` with `404`: only services call it,
through the broker.

**Through the gateway only.** Every request needs the gateway's
`X-Gateway-Key` (`401` otherwise), except `/health` and
`/.well-known/jwks.json`, which the gateway calls itself to probe the service
and to verify tokens. The player is the gateway's `X-User-Id`; this service
issues tokens but no longer verifies them. Its access rules stay: acting only
as yourself (`403` otherwise), and each service's `X-Service-Key` opens only
the endpoints that list it ([Access per endpoint](#access-per-endpoint)):
Battle, Monster Raid, Map, Guild (`SERVICE_KEY_GUILD`) and Package Registry
(`SERVICE_KEY_PACKAGE_REGISTRY`). Its port is not published in the shared
stack.

**Message Broker (v4.0.0):** a service's call the broker relays is accepted
with `X-Broker-Key` plus the caller's service key. Its events go to the topics
`user.friend_request_received`, `user.friend_request_accepted` and
`user.currency_changed`; each replica registers `battle.ended` and
`raid.completed` with Service Discovery and pays them at `POST /events`,
each `messageId` once ([events](#user-management-service-user-battle-go)), but
only with the sagas off (`SETTLEMENT_BY_SAGA=false`,
`RAID_REWARDS_BY_SAGA=false`). The stack runs both sagas, so there it
subscribes to neither.
gRPC on `50081` (`GetUser`, `GetBalance`, `AdjustCurrency`,
`GetRelationship`), registered as `metadata.grpcPort`. Check that it consumes:

```bash
curl -s http://localhost:8090/topics -H "X-Broker-Key: <BROKER_KEY>"
# with the sagas off, battle.ended and raid.completed list user-management-service;
# with the stack's default (both sagas on) they list only notification-service
```

**Limits:** `504` after `REQUEST_TIMEOUT_MS` (8 s, also Postgres's
`statement_timeout`), `503` + `Retry-After: 1` above `MAX_CONCURRENT_REQUESTS`
(50) at once. `GET /health` is outside both.

**Replicas:** the shared stack runs `USER_MANAGEMENT_REPLICAS` (3). Each
registers with Service Discovery as `http://<its hostname>:8081` once it is
listening, sends a heartbeat every 10 s, registers again if Service Discovery
forgot it, and deregisters on `SIGTERM` before it stops serving. Any replica
serves any request: accounts and balances are in the shared database, currency
adjustments are idempotent there, and every replica signs with the same key,
so a token from one verifies everywhere. `GET /health` adds the replica's
`instanceId` (its hostname), `uptimeSeconds`, `inFlightRequests` and
`maxConcurrentRequests`, and keeps answering `200` under load.

**Logs:** one JSON line per event with `time`, `level`, `service`,
`instanceId`, `requestId` and `msg`. Every request, refusals with their reason,
registrations, logins, currency adjustments and Service Discovery registration
are logged; passwords, tokens and keys never are. `X-Request-Id` from the
gateway is kept and sent back. `USER_MANAGEMENT_LOG_LEVEL` (`info`) sets how
much.

### Battle Service

**What it does:** runs turn-based PvP matches — damage from Tamagotchi levels,
the elemental type matchup and equipped boosts, turn tracking, and the reward
settlement (currency, XP, the loser's primary Tamagotchi) when a match ends.

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) with Compose
v2 (`docker compose version`). Nothing else: Compose starts its PostgreSQL and
its Redis. This service owns no user or
Tamagotchi records: it reads combat stats from Tamagotchi Service, package stat
definitions from Package Registry, and settles rewards through User Management.
Each of those falls back to an in-process mock while its URL is unset, so it
still runs standalone.

**Run it:**

```bash
cd battle-service
./run.sh
```

When it prints `battle-service is running on http://localhost:8082` you are
ready:

```bash
curl http://localhost:8082/health
# {"status":"ok","service":"battle-service","instanceId":"3f2a9c1b7d4e",
#  "uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":50}
```

It takes the same `stop` / `clean` / `logs` / `test` commands and the same
`PORT` override as above.

**Gateway routes:** `/battles/**` → Battle, including the combat reference at
`GET /battles/reference` (it was `/combat/reference`, which no gateway route
covers). `WS /battles/{battleId}/live` is negotiated, never proxied.

**Through the gateway only.** Every request needs the gateway's
`X-Gateway-Key` (`401` otherwise), except `/health` and the live sockets,
which clients open directly with the gateway's ticket. The player is the
gateway's `X-User-Id`, and the service no longer verifies tokens. Its own rules
stay: the actor a request names must be that player, and only the challenged
player may accept (`403` otherwise). The replicas publish no port: `ws-proxy`
publishes `8082` for the live socket and passes each connection on to one of
them.

**Live updates:** clients call the gateway's
`GET /ws/negotiate?path=/battles/{battleId}/live` with their token and connect
to the returned `wsUrl` (`ws://localhost:8082/battles/{battleId}/live?ticket=…`)
within 60 seconds, through `ws-proxy`. Battle checks the ticket against `GATEWAY_KEY`, keeps used ticket ids
in its own Redis (`battle-service-cache`) so each opens one socket, and sends
`turn_update` frames (on connect, then after every turn) and a final
`battle_end`. `BATTLE_MAX_WS_CONNECTIONS` (500) caps open sockets; the next one
is closed with `1013`. With several replicas, a turn played on one is
published on the Redis channel `battle:live` and every replica pushes it to
the sockets connected to it, so a client sees every turn whichever replica it
is on.

**Limits:** `504` after `REQUEST_TIMEOUT_MS` (8 s, also Postgres's
`statement_timeout`; each call to another service times out after 5 s), `503`
+ `Retry-After: 1` above `MAX_CONCURRENT_REQUESTS` (50) at once. `GET /health`
and the live sockets are outside both.

**Replicas:** the shared stack runs `BATTLE_REPLICAS` (3). Each registers
with Service Discovery as `http://<its hostname>:8082` once it is listening,
sends a heartbeat every 10 s, registers again if Service Discovery forgot it,
and deregisters on `SIGTERM` before it stops serving. Battles live in
PostgreSQL and used tickets in Redis, shared by every replica. `GET /health`
adds the replica's `instanceId` (its hostname), `uptimeSeconds`,
`inFlightRequests` and `maxConcurrentRequests`, and keeps answering `200`
under load.

**Logs:** one JSON line per event with `time`, `level`, `service`,
`instanceId`, `requestId` and `msg`: every request and every outgoing call,
refusals with their reason, live sockets, circuit breaker changes and Service
Discovery registration. `X-Request-Id` from the gateway is kept, sent back and
passed on in Battle's own calls. Tickets, tokens and keys are never logged.
`BATTLE_LOG_LEVEL` (`info`) sets how much.

**Circuit breaker:** each service Battle calls has its own breaker.
`BATTLE_CIRCUIT_BREAKER_THRESHOLD` (3) errors within the request timeout × 3.5
(8 s → 28 s) trip it: calls to that service then fail at once, and the request
needing it answers `503`, until the cooldown (the window) has passed and one
trial call succeeds. Timeouts, refused connections and `5xx` count; `4xx`
doesn't. Tripping is logged as an `ERROR` naming caller, target and endpoint.

**Through the Message Broker** (`BATTLE_BROKER_URL`, `http://message-broker:8090`
by default): every call carries `X-Broker-Key` and Battle's own
`X-Service-Key` (`SERVICE_KEY_BATTLE`), never a player's token, and goes to the
broker, which picks the instance and runs the circuit breaker. User Management
and Tamagotchi are called over gRPC at `message-broker:50051`
(`BATTLE_GRPC_DEPENDENCIES`), Package Registry over REST. The settlement comes
from `battle.ended`: User Management pays the currency and Tamagotchi awards
the XP and moves the captured Tamagotchi (`BATTLE_TAMAGOTCHI_BY_EVENT=true`), so
Battle makes neither call; it only publishes the event, with
`battle.request_received` and `battle.tamagotchi_captured`.

| Call | Owner | Transport | When |
|---|---|---|---|
| `GetTypeAdvantages` | Tamagotchi | gRPC | the type chart for damage |
| `GetTamagotchi` | Tamagotchi | gRPC | each fighter's stats and equipped boosts, on creating a battle |
| `GET /packages/{packageId}` | Package Registry | REST | the package's stat definitions |

On the broker Battle makes no call to User Management: the currency comes from
`battle.ended`. It stays in `BATTLE_GRPC_DEPENDENCIES` all the same.

`BATTLE_BROKER_URL` set empty turns the broker off: the calls then go through
the gateway (`USER_MANAGEMENT_SERVICE_URL`, `TAMAGOTCHI_SERVICE_URL` and
`PACKAGE_REGISTRY_SERVICE_URL`, `http://gateway:8080` by default) and Battle
pays the currency and calls Tamagotchi's `xp` and `transfer-owner` itself,
which the gateway no longer forwards (v4.2.0).
### Guild Service

**What it does:** owns guild identity, membership and roles
(owner/officer/member), guild search, and real-time guild chat over WebSocket.
Answers the membership question Monster Raid Service asks before accepting a
raid join.

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) with Compose
v2 — Compose starts PostgreSQL, and the service runs its versioned database
migrations on start-up. User Management is mocked with fixed test data until
it's reachable.

```bash
cd guild-service
cp .env.example .env        # then set a real password
docker compose up -d --build
curl http://localhost:8087/health
# {"status":"ok","service":"guild-service","instanceId":"<container hostname>","uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":40,"openChatSockets":0,"maxChatSockets":500}
```

Interactive API docs: <http://localhost:8087/docs>. Guild chat is a WebSocket
at `ws://localhost:8087/guilds/{guildId}/chat`; clients get its URL with a
single-use ticket from the gateway's `GET /ws/negotiate?path=/guilds/{guildId}/chat`
and then connect to the service directly — see the service README. In the
shared stack that address is **ws-proxy**, which hands the socket to one of
the replicas.

**Gateway routes:** `/guilds/**` and `/users/{userId}/guilds/**` → Guild;
`WS /guilds/{guildId}/chat` is negotiated, never proxied.

**Through the gateway or the Message Broker.** Every request needs the
gateway's `X-Gateway-Key` or the broker's `X-Broker-Key` (`401` otherwise,
except `/health` and `/docs`); the player is the gateway's `X-User-Id`, and
the service never verifies tokens. A call with only `X-Broker-Key` is a
service's: its `X-User-Id` is dropped, since every service knows the broker
key. `GET /guilds/{guildId}` also accepts Monster Raid's `X-Service-Key`
(`SERVICE_KEY_MONSTER_RAID`), through either. Limits: `504` after `REQUEST_TIMEOUT_MS` (8 s),
`503` + `Retry-After` above `MAX_CONCURRENT_REQUESTS` (40) at once, chat
sockets capped at `MAX_WS_CONNECTIONS` (500).

**Replicas:** the shared stack runs `GUILD_REPLICAS` (3), with no published
port: `ws-proxy` publishes `GUILD_PORT` (8087) for all of them and passes each
socket or HTTP call to one replica (see `ws-proxy/nginx.conf`). Any replica can
serve any socket: used tickets are in PostgreSQL, and a chat message saved on
one replica reaches the sockets on every other through PostgreSQL
`LISTEN/NOTIFY`. Migrations run under an advisory lock, so replicas can start
together. Each replica registers with Service Discovery as
`http://<its hostname>:8087`, sends a heartbeat every 10 s, registers again if
Service Discovery forgot it, and deregisters on `SIGTERM` before it stops
serving. `GET /health` adds `instanceId`, `uptimeSeconds`, `inFlightRequests`,
`maxConcurrentRequests` and the open chat sockets, and keeps answering `200`
under load.

**Logs:** one JSON line per event with `time`, `level`, `service`,
`instanceId`, `requestId` and `msg`: every request and outgoing call,
refusals with their reason, chat sockets, events, circuit breaker changes and
Service Discovery registration. `X-Request-Id` is passed on in Guild's own
calls. Keys, tokens and tickets are never logged.

**Outgoing calls and circuit breaker:** User Management (`GET /users/{userId}`,
`GET /users/{userId}/relationship/{targetId}`) with Guild's own
`X-Service-Key`, through the broker. In the shared stack
`GUILD_USER_MANAGEMENT_URL` is `grpc://message-broker:50051`: `GetUser` and
`GetRelationship` over gRPC. `http://message-broker:8090` sends the REST calls
through it instead (`/services/user-management-service/...` with
`X-Broker-Key`). 3 errors within `REQUEST_TIMEOUT_MS` × 3.5 (28 s) trip the
breaker: the request then answers `503` + `Retry-After` without calling, until
one trial call after the cooldown succeeds. Timeouts, refused connections and
`5xx` count; `4xx` doesn't. Every user must exist in User Management, so the
Postman collection first registers its players there (folder "Setup: real
players").

**Events:** inviting a member publishes `GuildInvitation`:

- with `GUILD_BROKER_URL` set (Lab 4, the shared stack's default) on the
  broker topic **`guild.invitation`**, which Notification subscribes to,
  payload `{userId, guildId, guildName, invitedBy, sentAt}` — `userId` (the
  invited player) moves into the payload, since the envelope has no field for
  it. The broker wraps it in the agreed envelope and delivers it to every
  subscriber until acked;
- with `GUILD_BROKER_URL` set empty in `.env`, on Notification's Redis
  channel `notification-events`, as in Lab 3:
  `{"type":"GuildInvitation","eventId","userId":"<invited player>","payload":{guildId, guildName, invitedBy, sentAt}}`.

**Receives events:** `POST /events`, broker only (`X-Broker-Key`). Each
`messageId` is recorded in PostgreSQL in the same transaction as its handling,
so a redelivered copy is acknowledged as `duplicate` on any replica; a failed
handler answers `500` and the broker delivers again. Guild subscribes to no
topic yet.

### Package Registry Service

**What it does:** maintains the registry of client packages, their
package-local Tamagotchi stat definitions (read by Battle and Tamagotchi
Services), and the Monster Raid configurations admins design, activate,
deactivate and cancel.

**Prerequisites:** [Docker](https://docs.docker.com/get-docker/) with Compose
v2 — Compose starts PostgreSQL, and the service runs its versioned database
migrations on start-up. Run on its own like this, User Management and Monster
Raid are built-in mocks; the shared stack calls the real ones through the
Message Broker.

```bash
cd package-registry-service
cp .env.example .env        # then set a real password
docker compose up -d --build
curl http://localhost:8088/health
# {"status":"ok","service":"package-registry-service","instanceId":"<container hostname>","uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":40}
```

Interactive API docs: <http://localhost:8088/docs>.

**Gateway routes:** `/packages/**`, `/admins/**` and `/raid-configs/**` →
Package Registry (`GET /packages` and `GET /packages/{packageId}` need no
token). No WebSocket endpoints.

**Through the gateway or the Message Broker.** Every request needs the
gateway's `X-Gateway-Key` or the broker's `X-Broker-Key` (`401` otherwise,
except `/health` and `/docs`) — the public package reads too; the player is
the gateway's `X-User-Id`, and the service never verifies tokens. A call with
only `X-Broker-Key` is a service's: its `X-User-Id` is dropped, so no service
can act as a player or admin. Limits: `504` after `REQUEST_TIMEOUT_MS` (8 s), `503` +
`Retry-After` above `MAX_CONCURRENT_REQUESTS` (40) at once, `504` if Monster
Raid does not answer within `MONSTER_RAID_TIMEOUT_MS` (5 s).

**Replicas:** the shared stack runs `PACKAGE_REGISTRY_REPLICAS` (3), with no
published port. The gateway finds them in Service Discovery; `ws-proxy`
publishes `PACKAGE_REGISTRY_PORT` (8088) only so direct HTTP calls (the Postman
collection) still reach one of them. All state is in PostgreSQL, migrations run
under an advisory lock, and the first admin is seeded with
`ON CONFLICT DO NOTHING`, so any replica can serve any request. Each replica
registers with Service Discovery as `http://<its hostname>:8088`, sends a
heartbeat every 10 s, and deregisters on `SIGTERM`. `GET /health` adds
`instanceId`, `uptimeSeconds`, `inFlightRequests` and `maxConcurrentRequests`.

**Logs:** one JSON line per event with `time`, `level`, `service`,
`instanceId`, `requestId` and `msg`: every request and outgoing call,
refusals with their reason, circuit breaker changes and Service Discovery
registration. `X-Request-Id` is passed on to Monster Raid. Keys and tokens are
never logged.

**Outgoing calls and circuit breaker:** Monster Raid (`POST /raids`) and User
Management (`GET /users/{userId}`), with Package Registry's own
`X-Service-Key`, both through the broker. In the shared stack
`PACKAGE_REGISTRY_MONSTER_RAID_URL` and `PACKAGE_REGISTRY_USER_MANAGEMENT_URL`
are `grpc://message-broker:50051`: `CreateRaid` and `GetUser` over gRPC.
`http://message-broker:8090` sends the REST calls through it instead. Each
call has its own breaker: 3 errors within
`REQUEST_TIMEOUT_MS` × 3.5 (28 s) trip it, the request then answers `503` +
`Retry-After` without calling, until one trial call after the cooldown
succeeds. Every user must exist in User Management, so the Postman collection
first registers its players there (folder "Setup: real players"); the acting
admin is `admin-1`, seeded from `PACKAGE_REGISTRY_INITIAL_ADMIN_USER_ID`.

**Events:** publishes none. **Receives** at `POST /events`, broker only
(`X-Broker-Key`), deduplicated by `messageId` in PostgreSQL like Guild's; it
subscribes to no topic yet.

### Gateway

**What it does:** the single entry point for players (Python + FastAPI, in
[`Dackohn/gateway`](https://github.com/Dackohn/gateway)). It checks the
player's token and passes each request on through the Message Broker; the
routes it forwards are the ones under [Endpoints](#endpoints).

**In the shared stack** it runs from `isstephy1/gateway:v5.0.2` on port `8080`.
Its interactive API docs are at <http://localhost:8080/gateway/docs>, and its
Postman collection is
[`collections/gateway.postman_collection.json`](collections/gateway.postman_collection.json).

Its own endpoints, which it answers itself:

| Endpoint | Access | Answer |
|---|---|---|
| `GET /health` | Public | `200 {"status":"ok","service":"gateway","version","instanceId","uptimeSeconds","inFlightRequests","maxConcurrentRequests"}` |
| `GET /health/services` | Public | `200 {"status":"ok","services":{"<service>":{"status":"ok","instances":[{"instanceId","url","status","code"}]}}}`; `503` with `"status":"degraded"` while a service has an instance down (that service is `degraded`, or `down` when none answers) |
| `GET /ws/negotiate?path=<socket path>` | Player | `200 {"wsUrl"}` (see [WebSockets](#websockets)); `401` without a valid token, `404` for a path that is not a socket |
| `GET /logs` | `X-Admin-Key` = `BROKER_ADMIN_KEY` | `200`, the logs as one JSON object per line (see [Download the logs](#3-download-the-logs)); `400` bad filter, `401` missing or wrong key, `503` Loki unreachable or `/logs` turned off |
| `GET /metrics` | Public | `200`, Prometheus text (see [Monitoring](#monitoring)) |

```bash
curl http://localhost:8080/health
curl http://localhost:8080/health/services    # every service behind it, and each replica
```

**Limits:** `504` after `GATEWAY_REQUEST_TIMEOUT_SECONDS` (10 s), `503` above
`GATEWAY_MAX_CONCURRENT_REQUESTS` (100) at once, or 50 at once for one service
(`503` with `Retry-After: 1`).
`GET /health` is outside these limits.

### Service Discovery

**What it does:** the registry of running service instances (Lab 3). Python
3.13 + FastAPI, in [`Dackohn/service-discovery`](https://github.com/Dackohn/service-discovery);
the full API is in its README.

**In the shared stack** it runs from `dackohn/service-discovery:v5.0.1` on
port `8089`, and every scaled service waits for it to be healthy. Set
`DISCOVERY_KEY` in `.env`; every service registering and the gateway use the
same value.

```bash
docker compose up -d service-discovery
curl http://localhost:8089/health
# {"status":"ok","service":"service-discovery","version":"3.2.0","instanceId":"…",
#  "uptimeSeconds":12,"inFlightRequests":0,"maxConcurrentRequests":100,
#  "services":8,"instances":18,"healthChecks":{...}}
curl -s localhost:8089/services -H "X-Discovery-Key: <DISCOVERY_KEY>"   # every instance
```

**On its own** (development): `cd service-discovery`, `cp .env.example .env`,
`docker compose up -d --build`. Interactive API docs:
<http://localhost:8089/docs>. The Postman collection is
[`collections/service-discovery.postman_collection.json`](collections/service-discovery.postman_collection.json).

| Endpoint | Who calls it | Answer |
|---|---|---|
| `POST /services/register` `{"service","url","instanceId?","healthUrl?","metadata?"}` | each instance, once it is listening | `201 {"instanceId","heartbeatIntervalSeconds":10,"ttlSeconds":30}`; `200` when an `instanceId` it already knows registers again |
| `PUT /services/{service}/instances/{instanceId}/heartbeat` | each instance, every `heartbeatIntervalSeconds` | `200`; `404` = forgotten, register again |
| `DELETE /services/{service}/instances/{instanceId}` | each instance, on shutdown | `204` |
| `GET /services/{service}` | the gateway | `200 {"service","instances":[...]}`; an unknown service has `[]` |
| `GET /services` | people, debugging | `200 {"services":{name:[...]}}` |
| `GET /health` | Docker, people | `200` with its own load and the health checks; public |

**How services use it:** on start-up `POST /services/register` with their own
instance URL, then `PUT /services/{service}/instances/{instanceId}/heartbeat`
every `heartbeatIntervalSeconds` (10 s), and `DELETE` on shutdown. An instance
whose heartbeats stop is dropped after `INSTANCE_TTL_SECONDS` (30 s). The
gateway reads `GET /services/{service}`. Every endpoint except `/health` needs
the shared `X-Discovery-Key`.

**Limits:** `504` after `REQUEST_TIMEOUT_SECONDS` (5 s), `503` + `Retry-After`
above `MAX_CONCURRENT_REQUESTS` (100) at once.

**Health checks and alerts:** every `DISCOVERY_HEALTH_CHECK_INTERVAL_SECONDS`
(10 s) it calls each registered instance's `/health` and reads its load,
`inFlightRequests / maxConcurrentRequests`. An instance at or above
`DISCOVERY_LOAD_ALERT_THRESHOLD` (0.8), unreachable, or not `ok` raises an alert
(a `WARNING` line), and `instance recovered` closes it. `GET /health` summarises
the checks (`healthChecks`).

**Telegram:** with `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` and `TELEGRAM_THREAD_ID`
in `.env` (ask Daniel for them privately; never commit them), every alert is also
posted to the team's Telegram alerts topic, at most one per instance every
`DISCOVERY_ALERT_COOLDOWN_SECONDS` (300 s), then one "Recovered". Left empty,
alerts stay in the log. Check the set-up with:

```bash
curl -X POST localhost:8089/alerts/test -H "X-Discovery-Key: <DISCOVERY_KEY>"
# {"sent":true,...} and a test message appears in the topic
```

Its README has the details: [Health checks and alerts](https://github.com/Dackohn/service-discovery#health-checks-and-alerts),
[Telegram alerts](https://github.com/Dackohn/service-discovery#telegram-alerts).

### Message Broker

**What it does:** carries service-to-service traffic. Python 3.13, in
[`Dackohn/message-broker`](https://github.com/Dackohn/message-broker); the full
API is in its README.

- **Subscriber-based queues:** `ANY /services/{service}/{path}` puts a request
  on that service's queue; one instance answers, and the reply goes back
  unchanged (`503` no live instance, `504` no reply in time, `502` unreachable).
- **Topic-based queues:** `POST /topics/{topic}/messages` with
  `{"source", "payload"}`; every service subscribed to the topic (the `topics`
  it registered with Service Discovery) gets one copy at `POST /events`, until
  it acks with a `2xx`.
- **Thread-per-request:** every request on its own thread, at most
  `BROKER_MAX_THREADS` (`503` above). `GET /topics` lists the topics and their
  subscribers.
- **Circuit breaker (moved here from the Gateway):** per instance, 3 errors
  within the timeout × 3.5 remove the instance and deregister it; see
  [Circuit breaker](#circuit-breaker).
- **gRPC:** port `50051` (`BROKER_GRPC_PORT` on the host) forwards each call to
  a healthy replica's `metadata.grpcPort`; see
  [gRPC between services](#grpc-between-services).
- **Load balancing (moved here from the Gateway):** each message goes to the
  **least loaded** healthy instance — the one with the fewest messages the
  broker is delivering to it right now; equals take turns (round-robin). So a
  slow replica gets no new work until it catches up. `GET /health` shows the
  load under `inFlightPerInstance`, and every `request delivered` /
  `event delivered` log line names the `instance` and its `inFlight`.
- **High availability:** a delivery that fails (timeout, refused connection,
  `5xx` — the circuit breaker's definition; never a `4xx`) goes straight to
  another healthy instance, at most `BROKER_MAX_REROUTES` (2) times, before the
  sender's deadline, and only when repeating it is safe: events (consumers
  dedupe by `messageId`), `GET`/`HEAD`/`OPTIONS`/`PUT`/`DELETE`, or any request
  whose connection was never made. A `POST` that timed out or got a `5xx` is
  never sent twice. Stopping a replica mid-run therefore gives clients no
  errors; each reroute is logged as `request rerouted` / `event rerouted`
  with the failed and the new instance.

**In the shared stack** it runs from `dackohn/message-broker:v5.0.2` on port
`8090`, waits for Service Discovery, registers itself there and reads every
service's instances from it. Every call except `GET /health` needs
`X-Broker-Key` (`BROKER_KEY` in `.env`).

```bash
docker compose up -d message-broker
curl http://localhost:8090/health
curl -s http://localhost:8090/topics -H "X-Broker-Key: <BROKER_KEY>"
```

#### Topics

Topic names are `<service>.<event>`, lowercase snake_case. A service
subscribes by listing the topics in its Service Discovery registration
(`"topics": [...]` on `POST /services/register`).

| Topic | Publisher | Subscribers | Payload defined in |
|---|---|---|---|
| `map.proximity_detected` | Map | Notification | Proximity Detected, in [Map Service](#map-service-map-raid-typescript) |
| `raid.started` | Monster Raid | Notification | `{raidId, guildId, userIds}`, in [Monster Raid Service](#monster-raid-service-map-raid-typescript) (`POST /raids`) |
| `raid.completed` | Monster Raid | Notification; User Management only with `RAID_REWARDS_BY_SAGA=false` | Raid Completed, in [Monster Raid Service](#monster-raid-service-map-raid-typescript) |
| `raid.failed` | Monster Raid | Notification | Raid Failed, in [Monster Raid Service](#monster-raid-service-map-raid-typescript) |
| `battle.ended` | Battle | Notification; Tamagotchi and User Management only with `SETTLEMENT_BY_SAGA=false` and `TAMAGOTCHI_APPLY_BATTLE_ENDED=true` | [Battle Service](#battle-service-user-battle-go) |
| `battle.request_received` | Battle | Notification | [Battle Service](#battle-service-user-battle-go) |
| `battle.tamagotchi_captured` | Battle | Notification | [Battle Service](#battle-service-user-battle-go) |
| `user.friend_request_received` | User Management | Notification | [User Management Service](#user-management-service-user-battle-go) |
| `guild.invitation` | Guild | Notification | [Guild Service](#guild-service-guild-registry-typescript) |

#### Publishing

```http
POST /topics/raid.completed/messages
X-Broker-Key: <BROKER_KEY>

{"source": "monster-raid-service", "payload": {...}, "messageId": "<uuid>"}
```

The broker answers `202 {"messageId", "topic", "subscribers"}` at once.
`messageId` is optional; send it, so a retried publish keeps its id. Use a
UUIDv5 of `<topic>:<the event's own id>` (e.g. the raid id) when the event has
one, so the same event always gets the same id. `timestamp` and `requestId` are
optional too.

#### Receiving: `POST /events`

Every subscribed service gets one copy per event, at `POST /events` on one of
its instances, with `X-Broker-Key`, `X-Request-Id` and `X-Message-Id`. The body
is the envelope:

```json
{"messageId": "<uuid>", "topic": "raid.completed", "source": "monster-raid-service",
 "requestId": "<id>", "timestamp": "2026-11-10T12:00:00Z", "payload": {...}}
```

- Check `X-Broker-Key` the way you check `X-Gateway-Key`.
- Answer `2xx` only **after** handling the event: that is the ack.
- A `messageId` you already handled answers `2xx` without doing it again. Keep
  the handled ids, e.g. in your Redis with a TTL.

#### Delivery guarantee

**At least once**, per subscribed service. A copy that isn't acked (no `2xx`,
no answer, or no reachable instance) is delivered again every
`BROKER_REDELIVERY_DELAY_SECONDS` (2 s), up to `BROKER_MAX_DELIVERY_ATTEMPTS`
(5) in all, and then moved to the **Dead Letter Channel**. So the same event can
arrive twice: dedupe by `messageId`.

**Durable queues:** every copy is stored on disk (SQLite on the `broker-data`
volume) before the broker answers `202`, and deleted once acked. After a broker
restart, the stored copies are delivered again. A subscriber with no running
instance keeps its copies waiting; they use no attempts.

**Dead Letter Channel:** copies whose attempts ran out, and events on a topic
nobody subscribes to, are kept with the reason and the last error:

```bash
curl -s http://localhost:8090/dead-letters -H "X-Admin-Key: <BROKER_ADMIN_KEY>"
curl -s "http://localhost:8090/dead-letters?topic=raid.completed&limit=20" -H "X-Admin-Key: <BROKER_ADMIN_KEY>"
```

It needs `BROKER_ADMIN_KEY`, not the broker key that every service holds.
`/health` shows `eventsStored` and `deadLetters`.

**Log download:** the gateway's `GET /logs` reads every service's logs from
Loki, as one NDJSON line per log line, with the same admin key:

```bash
curl -s "http://localhost:8080/logs?service=message-broker&since=15m" -H "X-Admin-Key: <BROKER_ADMIN_KEY>" -o broker.ndjson
curl -s "http://localhost:8080/logs?requestId=<id>" -H "X-Admin-Key: <BROKER_ADMIN_KEY>"
```

Filters: `service`, `level`, `requestId`, `since`, `until` and `limit` (at most
24 h and 5,000 lines per download). Tokens are redacted. It answers `401`
without the key and `503` when Loki is down.

### Data Warehouse and ETL

**What it does:** the ETL copies every service's data into the Data Warehouse,
one star schema for analysis (Lab 5, #214; the design is in "Data Warehouse"
and "ETL" under [Lab 5 Decisions](#lab-5-decisions)). Python 3.13 + FastAPI,
in [`Dackohn/etl-service`](https://github.com/Dackohn/etl-service) (the
`etl-service` submodule); its README lists the sources, the warehouse tables
and how to add a source.

**In the shared stack:**
- `data-warehouse`: PostgreSQL 16, published on `127.0.0.1:5440` only, its own
  volume. The ETL creates its schema at start-up; nobody else writes to it.
- `etl-service`: `dackohn/etl-service:v5.4.0` on port `8091`, **one replica**.
  It runs once at start-up, every `ETL_INTERVAL_SECONDS` (default `300`) and
  on `POST /runs`. It registers with Service Discovery (no topics), so
  Prometheus scrapes its `/metrics` and probes its `/health`.
- **Sources:** each one through its read-only role `etl_reader` and the address
  the service itself uses (pgpool after replication, so the ETL follows the
  primary). Every service with a PostgreSQL database is a source:

  | Source | Its URL | Into |
  |---|---|---|
  | User Management | `USER_MANAGEMENT_ETL_DB_URL` | `dim_user` (with the balance), `fact_currency_change`, `relationship` |
  | Battle | `BATTLE_ETL_DB_URL` | `fact_battle` |
  | Tamagotchi | `TAMAGOTCHI_ETL_DB_URL` | `dim_tamagotchi` |
  | Monster Raid | `MONSTER_RAID_ETL_DB_URL` | `fact_raid`, `fact_raid_participation` |
  | Guild | `GUILD_ETL_DB_URL` | `dim_guild`, `guild_membership` |
  | Package Registry | `PACKAGE_REGISTRY_ETL_DB_URL` | `dim_package`, `dim_raid_config`, `package_moderator`, `package_registration` |

  No `etl_reader` role can read a password hash, an email or a battle's turn
  log: each is granted named columns only. Map and Notification are not read
  (live locations that expire; a delivery queue). A source that is down is
  skipped (the run ends `partial`, or `failed` when no source loaded), and the
  next run catches up.

Set `DATA_WAREHOUSE_DB_USER`, `DATA_WAREHOUSE_DB_PASSWORD` and every
`<SERVICE>_ETL_DB_PASSWORD` in `.env`. `POST /runs` and `GET /runs/latest`
need `BROKER_ADMIN_KEY` as `X-Admin-Key` (`401` without it).

```bash
docker compose up -d etl-service
curl http://localhost:8091/health
curl -X POST http://localhost:8091/runs -H "X-Admin-Key: <BROKER_ADMIN_KEY>"
# {"runId":"…","status":"started"}    (409 with the running run's id while one is going)
curl http://localhost:8091/runs/latest -H "X-Admin-Key: <BROKER_ADMIN_KEY>"
# {"runId":"…","trigger":"manual","status":"ok","tables":{"dim_tamagotchi":
#   {"source":"tamagotchi","status":"ok","read":12,"written":12,"skipped":0}},"errors":[],…}
```

Query the warehouse (psql inside the container, or any client on
`localhost:5440`):

```bash
docker compose exec data-warehouse psql -U <DATA_WAREHOUSE_DB_USER> warehouse \
  -c "SELECT owner_id, count(*) AS tamagotchis, max(level) AS best_level
      FROM dim_tamagotchi GROUP BY owner_id ORDER BY tamagotchis DESC LIMIT 10"
```

Guild and Package Registry (#215) fill `dim_guild`, `guild_membership`,
`dim_package`, `dim_raid_config`, `package_moderator` and
`package_registration`, e.g. the biggest guilds and how often each guild's
raid configs went live:

```sql
SELECT g.name, count(m.user_id) AS members
FROM dim_guild g JOIN guild_membership m USING (guild_id)
GROUP BY g.name ORDER BY members DESC LIMIT 10;

SELECT g.name, rc.status, count(*) AS raid_configs
FROM dim_raid_config rc LEFT JOIN dim_guild g USING (guild_id)
GROUP BY g.name, rc.status ORDER BY g.name;
```

**Adding your service as a source:** give your database an `etl_reader` role
(see "ETL read-only access and `updated_at`"), add a module in the ETL's
`app/sources/` (its README shows how), and add your
`<SERVICE>_ETL_DB_URL` to the `etl-service` block of `docker-compose.yml`.

## Running the Whole System

[`docker-compose.yml`](docker-compose.yml) in this repository runs every
published service together with the database(s) it owns, from their Docker Hub
images — no source checkout of any service repo, just Docker.

```bash
cp .env.example .env     # its placeholders already run the stack locally
docker compose up -d
docker compose ps        # wait until everything is healthy
```

| Command | What it does |
|---|---|
| `docker compose up -d` | Start everything in the background |
| `docker compose ps` | Show what's running and whether it's healthy |
| `docker compose logs -f <service>` | Follow one service's logs |
| `docker compose down` | Stop everything, **keeping** all database data |
| `docker compose down -v` | Stop everything and **delete** every database volume |

### Monitoring

`docker compose up -d` also starts the monitoring stack, configured from
[`monitoring/`](monitoring/):

- **Prometheus** (`http://localhost:9090`) reads every replica from Service
  Discovery (`GET /prometheus/targets`), on every machine, and every 15 s:
  - scrapes `GET /metrics` on the replicas of the services that serve it
    (job `services`, labelled with the service as `job`), and on the gateway
    and Service Discovery (jobs `gateway` and `service-discovery`, listed in
    the config since they don't register);
  - probes the health URL of **every** replica of **every** service through the
    **blackbox exporter** (job `health`: `probe_success`, `probe_duration_seconds`),
    so a service without `/metrics` still shows whether each replica is up. The
    gateway and Service Discovery, which don't register, are probed too.

  A replica that starts or stops shows up or drops out on its own. The targets
  are under Status → Targets.
- **Promtail** ships every container's log lines from this stack to **Loki**,
  labelled with the Compose `service`, the `container`, the `level` and the
  `machine` (`main` here). For replicas on other machines, see
  [Logs from the other machines](#logs-from-the-other-machines).
- **Grafana** (`http://localhost:3000`, user `admin`, password
  `GRAFANA_ADMIN_PASSWORD` from `.env`) opens on the **Tamagotchi Go**
  dashboard, provisioned from
  [`monitoring/grafana/dashboards/tamagotchi-go.json`](monitoring/grafana/dashboards/tamagotchi-go.json).
  Change it by editing that JSON, not in the UI.

| Panel | What it shows |
|---|---|
| Replicas up | replicas answering their health check, per service, on every machine; a stopped replica drops out within 15 s |
| Replicas down / Health check time | the replicas whose health check fails now; the slowest health answer per service |
| Requests per second / Errors per second (5xx) / Client errors (4xx) | per service |
| Latency p95 | 95th percentile answer time per service, over 5 minutes |
| Requests per second per replica / In-flight requests per replica | how the load spreads over the replicas |
| Circuit breakers | each caller's breaker per called service: 0 closed, 1 half-open, 2 open |
| Request queue length / Event queue length | requests and event copies waiting in the broker, per queue |
| Requests through the broker | by target service and reply status |
| Event copies by outcome | delivered, acked, retried, dropped |
| Dead Letter Channel size | event copies dropped after every attempt failed |
| Events published | per topic and publisher |
| Logs | every container's logs, from every machine; filter by service, machine, level, or a `requestId` in the search box |

**Metrics every service serves**, so the dashboard covers it (`GET /metrics`,
Prometheus text format, no key, not routed by the gateway):

| Metric | Type | Labels |
|---|---|---|
| `http_requests_total` | counter | `method`, `route` (the route pattern, e.g. `/raids/:raidId`, never the raw path), `status` |
| `http_request_duration_seconds` | histogram | `method`, `route` |
| `http_requests_in_flight` | gauge | |
| `circuit_breaker_state` | gauge | `target`: 0 closed, 1 half-open, 2 open |

Leave `/health` and `/metrics` themselves out of the counts. In Node,
`prom-client` gives these; in Go, `prometheus/client_golang`; in Python,
`prometheus_client`. Then add your service's name to the `keep` list of the
`services` job in [`monitoring/prometheus/prometheus.yml`](monitoring/prometheus/prometheus.yml).
Today the Message Broker, User Management, Battle, Map, Monster Raid, Tamagotchi,
Notification, Guild and Package Registry serve them, and so do the gateway
(its `http_requests_total` also has `target`, the service a request was
forwarded to) and Service Discovery (plus `discovery_instances{service}`, the
live instances it lists per service). User Management and Battle use no library: a small exporter in
`internal/platform/metrics`, and Battle reports `circuit_breaker_state` for
each service it calls. Notification also serves
`notification_events_total{outcome}` (`handled`, `duplicate`, `failed`, `timed_out`,
`skipped`) and `notification_events_in_flight`.

#### Logs from the other machines

A machine that runs extra replicas (see [Running across machines](#running-across-machines))
needs nothing for its metrics: its replicas register their LAN address, and the
main machine's Prometheus scrapes and probes them there. Its **logs** stay on
that machine, though, so run one Promtail there, from a checkout of this
repository:

```bash
# that machine's .env:
MONITORING_LOKI_URL=http://192.168.1.10:3100   # the main machine's Loki
MONITORING_MACHINE_NAME=laptop-2               # its name in Grafana

docker compose -f monitoring/docker-compose.logs.yml --env-file .env up -d
```

The main machine publishes Loki on `MACHINES_BIND_IP` (port `LOKI_PUBLISHED_PORT`,
3100) with `docker-compose.machines.yml`. Grafana's **Machine** filter then
shows each machine's lines.

### Credentials

Configuration is read from the environment, never from committed files.
[`.env.example`](.env.example) holds placeholders only and is the file that
gets committed; `.env` holds the real values and is git-ignored. Never commit
`.env`, and never put a real password in `.env.example`.

Variables are prefixed with the service they belong to
(`USER_MANAGEMENT_DB_PASSWORD`, `BATTLE_DB_PASSWORD`, …), so entries from
different services cannot collide.

### Data persistence

Each database gets its own named volume, so data survives container restarts
and rebuilds. `docker compose down` keeps the volumes; only `down -v` deletes
them.

> Postgres creates its user only when it initialises an **empty** data
> directory. If you change a `*_DB_USER` or `*_DB_PASSWORD` after the volume
> exists, the change has no effect and connections are refused. Delete that
> volume (`docker compose down -v`) to reset it.

### Adding your service

Conventions, so entries do not collide — please follow them:

| Thing | Convention | Example |
|---|---|---|
| Service entry | the repo name | `guild-service` |
| Database entry | `<service>-db` | `guild-service-db` |
| Volume | `<service>-db-data` (replicated: `<service>-db-0..2-data`) | `battle-service-db-data` |
| Env prefix | `<SERVICE>_` | `GUILD_DB_PASSWORD` |
| Image | your published image, pinned to a version tag | `you/guild-service:v1.0.0` |

Reference your **published image**, never a `build:` context — the point is
that a teammate can run your service without your source. Pin a version tag
rather than `:latest`, so the file always describes a combination known to
work.

Databases deliberately publish no host port: services reach them over the
Compose network by service name. If you want `psql` access, add a `ports:`
entry locally rather than committing one, so we do not fight over `5432`.

Before merging, claim your host port in the table above and add your variables
to `.env.example` with placeholder values only.

**Credentials** come only from `.env`, which is git-ignored.
[`.env.example`](.env.example) holds placeholders and is what gets committed —
never put a real password in it. Variables are prefixed with their service
(`MAP_…`, `MONSTER_RAID_…`) so entries can't collide.

**Adding your service:** follow the conventions at the top of
`docker-compose.yml` (service/database/volume names, env prefix, a pinned
published image — never a `build:` context), claim a port in the table above,
and add your variables to `.env.example` with placeholder values only.

## Running across machines

Replicas of a service can run on several devices on the same network, not only
inside one Compose stack. One **main machine** runs the whole stack; any
machine, the main one included, can add **extra replicas** of a service, each
on its own port.

| Machine | Runs | Command |
|---|---|---|
| Main (e.g. `192.168.1.10`) | the whole stack, plus the machines override | `docker compose -f docker-compose.yml -f docker-compose.machines.yml up -d` |
| Any (e.g. `192.168.1.21`) | extra replicas of a service, nothing else | `docker compose -p <name> -f docker-compose.replica.yml up -d`, in that service's repo |

### How it works

- **Every extra replica registers an address other machines can reach**:
  `http://<host>:<port>`: the machine's IP or a dotted host name
  (e.g. `pc-denis.local`) and the replica's port, from its `.env`. The
  variables are named per service, e.g. Guild's `INSTANCE_HOST`/`PORT` and
  Map's `MAP_INSTANCE_HOST`/`MAP_PORT`. A bare name such
  as `pc-denis`, or a loopback address, still gets HTTP, but the gateway never
  hands it out for sockets. The main machine's Compose replicas keep
  registering their container hostname, as before.
- **One shared database and Redis per service**, on the main machine. The
  override publishes them, so extra replicas use the same data as the main
  ones. A database per machine would split the data.
- **HTTP:** the gateway takes every registered replica in turn (round-robin),
  extra ones included.
- **WebSockets:** with the override, the gateway runs with
  `WS_URLS_FROM_DISCOVERY=true`. `/ws/negotiate` takes the next replica in
  the same round-robin as HTTP. For an extra replica it returns that replica's
  own address, and the client connects straight to it. For one of the main
  machine's Compose replicas (registered with a container hostname, which
  clients can't reach) it returns the public URL, and `ws-proxy` hands the
  socket to one of them. So sockets split over all replicas, like HTTP. See
  [WebSockets](#websockets).
- **Clients reconnect.** When a replica stops, its sockets close (`1001` on
  shutdown, `1006` if it dies). The client calls `/ws/negotiate` again, which
  hands out a live replica, and re-fetches the current state: pub/sub doesn't
  keep messages sent while it was away.

### The main machine

```bash
# .env: everything as usual, plus this machine's LAN IP
MACHINES_BIND_IP=192.168.1.10
```

```bash
docker compose -f docker-compose.yml -f docker-compose.machines.yml up -d
```

The override publishes every database and Redis on `MACHINES_BIND_IP`.
Service Discovery and the gateway are published by the normal stack already.
Host ports follow the service's port, `808N` → Postgres `543N`, Redis `637N`:

| Store | Host port | Change with |
|---|---|---|
| `user-management-service-db` | `5431` | `USER_MANAGEMENT_DB_PUBLISHED_PORT` |
| `battle-service-db` | `5432` | `BATTLE_DB_PUBLISHED_PORT` |
| `battle-service-cache` | `6372` | `BATTLE_REDIS_PUBLISHED_PORT` |
| `tamagotchi-service-db` | `5433` | `TAMAGOTCHI_DB_PUBLISHED_PORT` |
| `notification-service-db` | `6374` | `NOTIFICATION_REDIS_PUBLISHED_PORT` |
| `map-service-db` | `6375` | `MAP_REDIS_PUBLISHED_PORT` |
| `monster-raid-service-db` | `5436` | `MONSTER_RAID_DB_PUBLISHED_PORT` |
| `monster-raid-service-cache` | `6376` | `MONSTER_RAID_REDIS_PUBLISHED_PORT` |
| `guild-service-db` | `5437` | `GUILD_DB_PUBLISHED_PORT` |
| `package-registry-service-db` | `5438` | `PACKAGE_REGISTRY_DB_PUBLISHED_PORT` |

A host port that is already taken stops that container with `port is already
allocated`. That happens when a service's standalone stack runs on the same
machine (Guild's and Package Registry's use `5437` and `5438` too) or a local
Postgres listens on `5432`; set that store's `*_PUBLISHED_PORT` in `.env`, and
the same port as `SHARED_DB_PORT` on the extra replicas.

**Firewall:** open on the main machine `8080` (gateway), `8089` (Service
Discovery), and the database and Redis ports of the services that have extra
replicas elsewhere. On every machine with extra replicas, open their ports
(below).

### Extra replicas

Each service's repo has a `docker-compose.replica.yml` that starts only the
service, with no database. It reads everything from its own `.env`: the main
machine's database (and Redis) and Service Discovery, the gateway's address
for outgoing calls, this machine's host or IP, and the port the replica
listens on, published 1:1.

**The variable names differ per service.** The `<SERVICE>_` rule is for this
repo's shared `.env`; a service's own `.env` uses its own names. Guild and
Package Registry use `INSTANCE_HOST` and `PORT`, Map uses `MAP_INSTANCE_HOST`
and `MAP_PORT`, and so on. Always take them from that service's README
("Run extra replicas"): with the wrong name, the replica quietly starts on its
default port. Two examples, on `192.168.1.21`:

Guild:

```bash
INSTANCE_HOST=192.168.1.21
PORT=18701
SERVICE_DISCOVERY_URL=http://192.168.1.10:8089
DISCOVERY_KEY=<the main machine's>
SHARED_DB_HOST=192.168.1.10
SHARED_DB_PORT=5437
DB_NAME=guild_db
DB_USER=guild_user
DB_PASSWORD=<the main machine's GUILD_DB_PASSWORD>
GATEWAY_KEY=<the main machine's>
USER_MANAGEMENT_URL=http://192.168.1.10:8080
```

Map (an excerpt: the rest is in Map's README):

```bash
MAP_INSTANCE_HOST=192.168.1.21
MAP_PORT=18501
MAP_REDIS_URL=redis://:<MAP_REDIS_PASSWORD>@192.168.1.10:6375
```

Outgoing calls go to the gateway's real address (`http://192.168.1.10:8080`),
never `http://gateway:8080`, which only exists inside the main stack.

Check that a replica joined: `GET http://192.168.1.10:8089/services/<service>`
with `X-Discovery-Key` lists its address, and the gateway's request log shows
it in `instanceUrl`.

### How many replicas

- **On the main machine, automatic:** `<SERVICE>_REPLICAS` in `.env`
  (e.g. `GUILD_REPLICAS=3`) sets how many Compose replicas run. They share the
  service's port inside Docker, publish none, and take sockets through
  `ws-proxy`.
- **Extra replicas, on any machine:** one Compose project per replica, each
  with its own port. A loop starts several. It sets **that service's** port
  variable (see its README), so the loop differs per service:

  ```bash
  # three Guild replicas on this machine: ports 18701-18703 (Guild's PORT)
  for i in 1 2 3; do
    PORT=1870$i docker compose -p guild-$i -f docker-compose.replica.yml up -d
  done

  # three Map replicas: ports 18501-18503 (Map's MAP_PORT)
  for i in 1 2 3; do
    MAP_PORT=1850$i docker compose -p map-$i -f docker-compose.replica.yml up -d
  done
  ```

  ```powershell
  # the Guild loop in PowerShell
  1..3 | ForEach-Object { $env:PORT = "1870$_"; docker compose -p "guild-$_" -f docker-compose.replica.yml up -d }
  ```

  Stop one with `docker compose -p guild-2 -f docker-compose.replica.yml down`:
  it deregisters first.
- **Port ranges:** a service on `808N` uses `18N01`–`18N99` for its extra
  replicas, so they never collide, on any machine:

  | Service | Port | Extra replicas |
  |---|---|---|
  | User Management | `8081` | `18101`–`18199` |
  | Battle | `8082` | `18201`–`18299` |
  | Tamagotchi | `8083` | `18301`–`18399` |
  | Notification | `8084` | `18401`–`18499` |
  | Map | `8085` | `18501`–`18599` |
  | Monster Raid | `8086` | `18601`–`18699` |
  | Guild | `8087` | `18701`–`18799` |
  | Package Registry | `8088` | `18801`–`18899` |

Which services support it: every service needs a host setting and a
`docker-compose.replica.yml`. Guild and Package Registry (#141), Tamagotchi and
Notification (#140), and Map and Monster Raid (#142) have them; User Management
and Battle follow in #139. Each service's README has its variables.

### Security

Publishing the databases is the risky part of this setup:

- **Only on the local network.** The override binds them to
  `MACHINES_BIND_IP`, the main machine's LAN address, not `0.0.0.0`. Never
  forward these ports on the router, and don't run this on public Wi-Fi.
- **Strong passwords.** Every `*_DB_PASSWORD` and `*_REDIS_PASSWORD` in `.env`
  is now reachable from the network: generate them
  (`openssl rand -hex 32`), never keep `change_me`.
- **Only for as long as needed.** Without the override, the single-machine
  stack publishes no database, as before.

## API Collections

[`collections/`](collections) holds a Postman collection per service, covering
every endpoint including the failure paths. This is how you check a service
works without cloning its repo.

| Collection | Service | Targets |
|---|---|---|
| [`user-management-service`](collections/user-management-service.postman_collection.json) | User Management, through the gateway and the Message Broker | `http://localhost:8080`, `http://localhost:8090` |
| [`battle-service`](collections/battle-service.postman_collection.json) | Battle, through the gateway | `http://localhost:8080` |
| [`tamagotchi-service`](collections/tamagotchi-service.postman_collection.json) | Tamagotchi, through the gateway and the Message Broker | `http://localhost:8080`, `http://localhost:8090` |
| [`notification-service`](collections/notification-service.postman_collection.json) | Notification, through the gateway | `http://localhost:8080` |
| [`map-service`](collections/map-service.postman_collection.json) | Map, through the gateway | `http://localhost:8080` |
| [`monster-raid-service`](collections/monster-raid-service.postman_collection.json) | Monster Raid, through the gateway | `http://localhost:8080` |
| [`guild-service`](collections/guild-service.postman_collection.json) | Guild | `http://localhost:8087` |
| [`package-registry-service`](collections/package-registry-service.postman_collection.json) | Package Registry | `http://localhost:8088` |
| [`gateway`](collections/gateway.postman_collection.json) | Gateway (including `GET /logs`), with Guild and Package Registry behind it | `http://localhost:8080` |
| [`message-broker`](collections/message-broker.postman_collection.json) | Message Broker: topics, events, requests through a service's queue, sagas | `http://localhost:8090` |
| [`service-discovery`](collections/service-discovery.postman_collection.json) | Service Discovery: register, heartbeat, deregister, and the replicas of the stack | `http://localhost:8089` |
| [`lab5-demo`](collections/lab5-demo.postman_collection.json) | The Lab 5 demo, one folder per grade (warehouse and ETL, replication, cache, hashing, sagas) | `http://localhost:8080`, `http://localhost:8090`, `http://localhost:8091`, `http://localhost:9090`, `http://localhost:8088` |

Start the service, then in Postman use *File → Import*, select the `.json` and
press **Run** — each collection runs top to bottom as one scenario, capturing
ids into collection variables as it goes. They also run headlessly:

```bash
npx newman run collections/user-management-service.postman_collection.json --env-var brokerKey=<BROKER_KEY> --env-var battleServiceKey=<SERVICE_KEY_BATTLE> --env-var guildServiceKey=<SERVICE_KEY_GUILD> --env-var mapServiceKey=<SERVICE_KEY_MAP>
npx newman run collections/battle-service.postman_collection.json --env-var gatewayKey=<GATEWAY_KEY>
npx newman run collections/tamagotchi-service.postman_collection.json --env-var gatewayKey=<GATEWAY_KEY> --env-var brokerKey=<BROKER_KEY> --env-var battleServiceKey=<SERVICE_KEY_BATTLE> --env-var monsterRaidServiceKey=<SERVICE_KEY_MONSTER_RAID>
npx newman run collections/notification-service.postman_collection.json --env-var brokerKey=<BROKER_KEY>
npx newman run collections/map-service.postman_collection.json
npx newman run collections/monster-raid-service.postman_collection.json --env-var packageRegistryServiceKey=<PACKAGE_REGISTRY_MONSTER_RAID_SERVICE_KEY> --env-var brokerKey=<BROKER_KEY>
npx newman run collections/guild-service.postman_collection.json --env-var gatewayKey=<GATEWAY_KEY> --env-var monsterRaidServiceKey=<SERVICE_KEY_MONSTER_RAID> --env-var brokerKey=<BROKER_KEY>
npx newman run collections/package-registry-service.postman_collection.json --env-var gatewayKey=<GATEWAY_KEY> --env-var brokerKey=<BROKER_KEY>
npx newman run collections/gateway.postman_collection.json --env-var monsterRaidServiceKey=<SERVICE_KEY_MONSTER_RAID> --env-var adminKey=<BROKER_ADMIN_KEY>
npx newman run collections/message-broker.postman_collection.json --env-var brokerKey=<BROKER_KEY> --env-var adminKey=<BROKER_ADMIN_KEY>
npx newman run collections/service-discovery.postman_collection.json --env-var discoveryKey=<DISCOVERY_KEY>
```

The **lab5-demo** collection is not in the block above: it is sent by hand in
Postman, top to bottom, during the demo. Run its folder `0. Before the demo`
first (it creates the demo player and its token). Steps whose name starts with
`MANUAL:` are done in a terminal or Docker Desktop (stopping a database node,
a cache node, ...); their description says what to do.

The **message-broker** collection calls the broker directly with its key: it
lists the topics, publishes an event, sends a request for Guild through its
queue (the shared stack runs 3 Guild replicas) and starts and reads sagas. The
**service-discovery** collection registers a test instance under its own
service name, heartbeats and deregisters it, then lists the replicas of the
shared stack.

The **map-service** and **monster-raid-service** collections run the whole
system the way a client does, through the gateway: each run registers new
players, logs them in at User Management, and uses real data — friendships
and an enemy from User Management for Map; a guild from Guild and a Tamagotchi
from Tamagotchi for Monster Raid. They also show what the services refuse
(no token, acting as someone else, a player on an internal endpoint, a direct
call that skips the gateway).

The **gateway** collection exercises the system the way a client app does:
players register and log in through the gateway (real User Management tokens),
the gateway checks every token, and Guild and Package Registry are reached
only through it. It covers the gateway's own endpoints, its authorization
(missing, invalid and forged credentials, and a service key alone, which the
gateway refuses since services go through the Message Broker), WebSocket
negotiation for guild chat, routing to both services, and the four
service-only endpoints answering `404` there. It needs the gateway, User Management,
Guild and Package Registry running with the same `GATEWAY_KEY`. Package
Registry's admin-only success paths stay in that service's own collection:
admins are seeded by user id, and User Management issues new ids on every run.

The **user-management-service** and **battle-service** collections go through
the gateway like a client app: their players register and log in through User
Management, and each acts with their own token. Battle's run ends by checking
that the winner was paid, by the settlement saga or, with it off, by User
Management from the `battle.ended` event. User Management's two currency
adjustments are service-only, so they go through the Message Broker with its
key and Battle's (`brokerKey`, `battleServiceKey`). Its "Through the Message
Broker" folder shows each service key opening only its own endpoints (Guild
reads a user, Map may not adjust currency, the broker key alone is refused),
and a `battle.ended` event published twice on the broker paying the winner
once. That last check needs `SETTLEMENT_BY_SAGA=false`; with the stack's
default (the saga) User Management doesn't subscribe, and the run checks that
the event paid nothing instead.

The **tamagotchi-service** and **notification-service** collections go through
the gateway the same way, with new players on every run. Battle (`xp`,
`transfer-owner`) and Monster Raid (`GET /tamagotchis/{id}`) are played with
their service keys. The Tamagotchi collection's `battle.ended` folder works
the same way: the XP arrives with `TAMAGOTCHI_APPLY_BATTLE_ENDED=true`, and
with the stack's default it checks that the event changes nothing; the saga
steps after it count from either level. Stat updates are checked against Package Registry, so the
Tamagotchi collection first registers a package directly at Package Registry
as the seeded admin (`packageAdminId`, `admin-1` by default), the one step that
skips the gateway. Both show what the services refuse (no token, acting as
someone else, forged identity headers, a player or the wrong service key on
Battle's endpoints, a direct call). Notifications only come from Redis events,
so a new player's inbox is empty and "Mark my notification as read" is
skipped; publish an event for that player (Notification's README, Events
Consumed) to see it run.

**Keys.** Some collections send a key. Their defaults are the placeholders from
`.env.example` (`change_me`, `change_me_battle`, `change_me_guild`, ...), so
they work on a stack started from an untouched `.env.example`. If you changed a
key in your `.env`, pass the new value with `--env-var`, as above, or set the
collection variable in Postman:

| Collection | Variable | Value from `.env` |
|---|---|---|
| guild-service, package-registry-service | `gatewayKey` | `GATEWAY_KEY` (they call their service directly, so they play the gateway) |
| tamagotchi-service, battle-service | `gatewayKey` | `GATEWAY_KEY` (their setup step registers a package directly at Package Registry) |
| lab5-demo | `gatewayKey` | `GATEWAY_KEY` |
| guild-service, gateway, tamagotchi-service | `monsterRaidServiceKey` | `SERVICE_KEY_MONSTER_RAID` |
| monster-raid-service | `packageRegistryServiceKey` | `PACKAGE_REGISTRY_MONSTER_RAID_SERVICE_KEY` |
| user-management-service, tamagotchi-service | `battleServiceKey` | `SERVICE_KEY_BATTLE` |
| user-management-service | `guildServiceKey`, `mapServiceKey` | `SERVICE_KEY_GUILD`, `SERVICE_KEY_MAP` |
| user-management-service, notification-service, tamagotchi-service, monster-raid-service, guild-service, package-registry-service, message-broker, lab5-demo | `brokerKey` | `BROKER_KEY` |
| gateway, message-broker, lab5-demo | `adminKey` | `BROKER_ADMIN_KEY` (the admin key shared by the broker's saga reads, the ETL's run and report, and the gateway's `GET /logs`) |
| service-discovery | `discoveryKey` | `DISCOVERY_KEY` |

Adding yours: export in Postman **v2.1** format, name it
`<service-name>.postman_collection.json`, and add a row to the table.

## Docker Hub Images

Every service is published as a **public** Docker Hub image, tagged with its
version. These are the images [`docker-compose.yml`](docker-compose.yml) runs,
each **pinned to an exact version**, never `:latest`, so everyone runs the
same images and a bug report can name the version it was found in. When a
fix is validated, its new version replaces the tag here and in the compose
file on `main` (see [Bug Hunt: for testers](#bug-hunt-for-testers)).

| Service | Image | Needs | Port |
|---|---|---|---|
| User Management | [`pshasuleiman/user-management-service:v5.1.2`](https://hub.docker.com/r/pshasuleiman/user-management-service) | PostgreSQL 16 | `8081` |
| Battle | [`pshasuleiman/battle-service:v5.1.2`](https://hub.docker.com/r/pshasuleiman/battle-service) | PostgreSQL 16 + Redis 7 | `8082` |
| Tamagotchi | [`dan1el50/tamagotchi-service:v5.4.0`](https://hub.docker.com/r/dan1el50/tamagotchi-service) | PostgreSQL 16 | `8083` |
| Notification | [`dan1el50/notification-service:v5.1.0`](https://hub.docker.com/r/dan1el50/notification-service) | Redis 7 | `8084` |
| Map | [`dackohn/map-service:v5.0.1`](https://hub.docker.com/r/dackohn/map-service) | Redis 7 | `8085` |
| Monster Raid | [`dackohn/monster-raid-service:v5.0.1`](https://hub.docker.com/r/dackohn/monster-raid-service) | PostgreSQL 16 + Redis 7 | `8086` |
| Guild | [`isstephy1/guild-service:v5.3.2`](https://hub.docker.com/r/isstephy1/guild-service) | PostgreSQL 16 | `8087` |
| Package Registry | [`isstephy1/package-registry-service:v5.3.2`](https://hub.docker.com/r/isstephy1/package-registry-service) | PostgreSQL 16 | `8088` |
| Gateway | [`isstephy1/gateway:v5.0.2`](https://hub.docker.com/r/isstephy1/gateway) | — | `8080` |
| ETL | [`dackohn/etl-service:v5.4.0`](https://hub.docker.com/r/dackohn/etl-service) | PostgreSQL 16 (the Data Warehouse) | `8091` |

### Image tags

Images are tagged **`vX.Y.Z`**, and every release also moves **`latest`**.
The team's rule, applied by each repo's release workflow
(`.github/workflows/release.yml`):

| Part | Changes when | Example |
|---|---|---|
| **X** | by hand: `MAJOR` in the workflow, e.g. `3` for Lab 3; the next release is `vX.0.0` | `v2.4.1` → `v3.0.0` |
| **Y** | a `feature/*` branch is merged into `dev` | `v2.0.3` → `v2.1.0` |
| **Z** | any other branch is merged into `dev`: `fix/*`, `chore/*`, `docs/*`, `ci/*`, `refactor/*`, `test/*`, `perf/*` | `v2.1.0` → `v2.1.1` |

- **Merge into `dev`:** the tests run, the image is built and pushed as the
  new `vX.Y.Z`, and only then is the git tag `vX.Y.Z` created on the commit.
  The branch prefixes are CONTRIBUTING's change types; a direct push to `dev`,
  or a branch that follows none of them, publishes nothing.
- **Merge `dev` into `main`:** `latest` is pointed at the version that was
  merged — the same image built and tested on `dev`, not a rebuild.
- **Every image is published for `linux/amd64` and `linux/arm64`** under the
  same tag (Intel/AMD machines and Apple Silicon Macs); Docker picks the right
  one, so `docker-compose.yml` needs no per-platform changes.
- **A version is never overwritten**, so `vX.Y.Z` always means the same image.
  The previous version is read from the repo's git tags, and the merged branch
  from GitHub's merge commit (`Merge pull request #N from <user>/feature/...`) —
  one more reason PRs are merged with a merge commit.

Older tags (`v1.x.y` from Lab 1, and the single `v2` tag Guild and Package
Registry used briefly in Lab 2) stay on Docker Hub; new releases follow the
rule above.

**Requirements for running them:**

- Docker with Compose v2 (`docker compose version`) — no language toolchain or
  local database needed.
- A `.env` copied from [`.env.example`](.env.example). Its placeholders work
  as they are; change them only if you expose the stack (see
  [Security](#security)). Passwords are embedded in connection URLs, so new
  ones must be URL-safe (`openssl rand -hex 16`).
- The host ports above free on your machine (override with the `*_PORT`
  variables if not).

Each image exposes `GET /health` and carries a Docker `HEALTHCHECK`, so
`docker compose ps` reports it as `healthy` once it's serving.
