# Helia IPFS API Documentation

## Overview

Helia is a modular, lightweight IPFS implementation designed for modern JavaScript environments. It provides content-addressed storage, distributed networking, and data management capabilities through a clean, composable API architecture.

## Core Architecture

```mermaid
graph TB
    Application[Application Layer]

    subgraph Helia Core
        HeliaInterface[Helia Interface]
        Blockstore[Block Storage]
        Datastore[Datastore]
        Pins[Pin Management]
        Routing[Routing]
        DNS[DNS Resolution]
        Metrics[Metrics Collection]
    end

    subgraph Networking
        Libp2p[Libp2p Node]
        BlockBrokers[Block Brokers]
        ContentRouting[Content Routing]
        PeerRouting[Peer Routing]
    end

    subgraph Storage
        LocalBlockstore[Local Blockstore]
        LocalDatastore[Local Datastore]
        GarbageCollection[Garbage Collection]
    end

    Application --> HeliaInterface
    HeliaInterface --> Blockstore
    HeliaInterface --> Datastore
    HeliaInterface --> Pins
    HeliaInterface --> Routing
    HeliaInterface --> DNS
    HeliaInterface --> Metrics

    Blockstore --> BlockBrokers
    Blockstore --> LocalBlockstore

    Routing --> ContentRouting
    Routing --> PeerRouting

    BlockBrokers --> Libp2p
    ContentRouting --> Libp2p
    PeerRouting --> Libp2p

    Pins --> LocalDatastore
    GarbageCollection --> Blockstore
    GarbageCollection --> Pins
```

## Main Helia Interface

### Core Helia Type

```mermaid
classDiagram
    class Helia {
        <<interface>>
        +libp2p: Libp2p
        +blockstore: Blocks
        +datastore: Datastore
        +pins: Pins
        +logger: ComponentLogger
        +routing: Routing
        +dns: DNS
        +metrics?: Metrics
        +start(): Promise~void~
        +stop(): Promise~void~
        +gc(options?: GCOptions): Promise~void~
        +getCodec: CodecLoader
        +getHasher: HasherLoader
    }

    class GCOptions {
        <<interface>>
        +signal?: AbortSignal
        +onProgress?: Function
    }

    class CodecLoader {
        <<interface>>
        +load(code: number): Await~BlockCodec~
    }

    class HasherLoader {
        <<interface>>
        +load(code: number): Await~MultihashHasher~
    }

    Helia --> GCOptions
    Helia --> CodecLoader
    Helia --> HasherLoader
```

### Initialization Options

```mermaid
classDiagram
    class HeliaInit {
        <<interface>>
        +libp2p: Libp2p | Libp2pOptions
        +start?: boolean
        +keychain?: KeychainInit
        +blockstore: Blockstore
        +datastore: Datastore
        +hashers?: MultihashHasher[]
        +loadHasher?: Function
        +codecs?: BlockCodec[]
        +loadCodec?: Function
        +blockBrokers: BlockBroker[]
        +holdGcLock?: boolean
        +logger?: ComponentLogger
        +routers?: Routing[]
        +providerLookupConcurrency?: number
        +components?: Record~string, any~
        +dns?: DNS
        +metrics?: Metrics
    }

    class KeychainInit {
        <<interface>>
        +pass?: string
        +dek?: DEKConfig
    }

    class DEKConfig {
        <<interface>>
        +keyLength?: number
        +iterationCount?: number
        +salt?: string
        +hash?: string
    }

    HeliaInit --> KeychainInit
    KeychainInit --> DEKConfig
```

## Block Storage System

### Blocks Interface

```mermaid
classDiagram
    class Blocks {
        <<interface>>
        +has(cid: CID, options?: HasOptions): Promise~CID~
        +get(cid: CID, options?: GetOptions): Promise~Uint8Array~
        +put(cid: CID, block: Uint8Array, options?: PutOptions): Promise~CID~
        +delete(cid: CID, options?: DeleteOptions): Promise~void~
        +getMany(cids: AsyncIterable~CID~, options?: GetManyOptions): AsyncIterable~Pair~
        +putMany(blocks: AsyncIterable~Pair~, options?: PutManyOptions): AsyncIterable~CID~
        +deleteMany(cids: AsyncIterable~CID~, options?: DeleteManyOptions): AsyncIterable~CID~
        +getAll(options?: GetAllOptions): AsyncIterable~Pair~
        +createSession(root: CID, options?: CreateSessionOptions): SessionBlockstore
    }

    class Pair {
        <<interface>>
        +cid: CID
        +block: Uint8Array
    }

    class SessionBlockstore {
        <<interface>>
        +has(cid: CID, options?: HasOptions): Promise~CID~
        +get(cid: CID, options?: GetOptions): Promise~Uint8Array~
        +put(cid: CID, block: Uint8Array, options?: PutOptions): Promise~CID~
        +delete(cid: CID, options?: DeleteOptions): Promise~void~
        +close(): void
    }

    Blocks --> Pair
    Blocks --> SessionBlockstore
```

### Block Options

```mermaid
classDiagram
    class GetOfflineOptions {
        <<interface>>
        +offline?: boolean
    }

    class ProviderOptions {
        <<interface>>
        +providers?: Array~PeerId | Multiaddr~
    }

    class BlockRetrievalOptions {
        <<interface>>
        +validateFn?: Function
        +maxSize?: number
        +signal?: AbortSignal
        +onProgress?: Function
    }

    class CreateSessionOptions {
        <<interface>>
        +minProviders?: number
        +maxProviders?: number
        +signal?: AbortSignal
        +onProgress?: Function
    }

    GetOfflineOptions <|-- BlockRetrievalOptions
    ProviderOptions <|-- BlockRetrievalOptions
    ProviderOptions <|-- CreateSessionOptions
```

### Block Progress Events

```mermaid
classDiagram
    class BlockProgressEvents {
        <<enumeration>>
        blocks:put:duplicate
        blocks:put:providers:notify
        blocks:put:blockstore:put
        blocks:get:providers:want
        blocks:get:blockstore:get
        blocks:get:blockstore:put
        blocks:get-many:blockstore:get-many
        blocks:get-many:providers:want
        blocks:get-many:blockstore:put
        blocks:delete:blockstore:delete
        blocks:delete-many:blockstore:delete-many
    }
```

## Block Brokers

### BlockBroker Interface

```mermaid
classDiagram
    class BlockBroker {
        <<interface>>
        +retrieve(cid: CID, options?: BlockRetrievalOptions): Promise~Uint8Array~
        +announce(cid: CID, block: Uint8Array, options?: BlockAnnounceOptions): Promise~void~
        +createSession(options?: CreateSessionOptions): BlockBroker
    }

    class BlockRetrievalOptions {
        <<interface>>
        +validateFn?: Function
        +maxSize?: number
        +signal?: AbortSignal
        +onProgress?: Function
        +providers?: Array~PeerId | Multiaddr~
    }

    class BlockAnnounceOptions {
        <<interface>>
        +signal?: AbortSignal
        +onProgress?: Function
    }

    BlockBroker --> BlockRetrievalOptions
    BlockBroker --> BlockAnnounceOptions
```

## Pin Management

### Pins Interface

```mermaid
classDiagram
    class Pins {
        <<interface>>
        +add(cid: CID, options?: AddOptions): AsyncGenerator~CID~
        +rm(cid: CID, options?: RmOptions): AsyncGenerator~CID~
        +ls(options?: LsOptions): AsyncGenerator~Pin~
        +get(cid: CID, options?: AbortOptions): Promise~Pin~
        +isPinned(cid: CID, options?: IsPinnedOptions): Promise~boolean~
        +setMetadata(cid: CID, metadata?: Record, options?: AbortOptions): Promise~void~
    }

    class Pin {
        <<interface>>
        +cid: CID
        +depth: number
        +metadata: Record~string, string | number | boolean~
    }

    class PinType {
        <<enumeration>>
        recursive
        direct
        indirect
    }

    class AddOptions {
        <<interface>>
        +depth?: number
        +metadata?: Record
        +signal?: AbortSignal
        +onProgress?: Function
    }

    class RmOptions {
        <<interface>>
        +signal?: AbortSignal
    }

    class LsOptions {
        <<interface>>
        +cid?: CID
        +signal?: AbortSignal
    }

    Pins --> Pin
    Pin --> PinType
    Pins --> AddOptions
    Pins --> RmOptions
    Pins --> LsOptions
```

### Pin Events

```mermaid
classDiagram
    class AddPinEvents {
        <<event>>
        helia:pin:add
    }
```

## Routing System

### Routing Interface

```mermaid
classDiagram
    class Routing {
        <<interface>>
        +provide(cid: CID, options?: RoutingOptions): Promise~void~
        +cancelReprovide(key: CID, options?: AbortOptions): Promise~void~
        +findProviders(cid: CID, options?: RoutingOptions): AsyncIterable~Provider~
        +put(key: Uint8Array, value: Uint8Array, options?: RoutingOptions): Promise~void~
        +get(key: Uint8Array, options?: RoutingOptions): Promise~Uint8Array~
        +findPeer(peerId: PeerId, options?: RoutingOptions): Promise~PeerInfo~
        +getClosestPeers(key: Uint8Array, options?: RoutingOptions): AsyncIterable~PeerInfo~
    }

    class RoutingOptions {
        <<interface>>
        +useNetwork?: boolean
        +useCache?: boolean
        +validate?: boolean
        +signal?: AbortSignal
        +onProgress?: Function
    }

    class Provider {
        <<interface>>
        +id: PeerId
        +multiaddrs: Multiaddr[]
        +protocols?: string[]
    }

    class PeerInfo {
        <<interface>>
        +id: PeerId
        +multiaddrs: Multiaddr[]
    }

    Routing --> RoutingOptions
    Routing --> Provider
    Routing --> PeerInfo
    Provider --|> PeerInfo
```

### Routing Protocols

```mermaid
graph LR
    subgraph Content Routing
        Provide[Provide Content]
        FindProviders[Find Providers]
        CancelReprovide[Cancel Reprovide]
    end

    subgraph Peer Routing
        FindPeer[Find Peer]
        GetClosestPeers[Get Closest Peers]
    end

    subgraph DHT Operations
        Put[Put Record]
        Get[Get Record]
    end

    Provide --> DHT[DHT Network]
    FindProviders --> DHT
    CancelReprovide --> DHT

    FindPeer --> DHT
    GetClosestPeers --> DHT

    Put --> DHT
    Get --> DHT
```

## Storage Implementation

### BlockStorage Class

```mermaid
classDiagram
    class BlockStorage {
        +lock: Mortice
        -child: Blocks
        -pins: Pins
        -started: boolean
        +constructor(blockstore: Blocks, pins: Pins, options?: BlockStorageInit)
        +isStarted(): boolean
        +start(): Promise~void~
        +stop(): Promise~void~
        +unwrap(): Blockstore
        +put(cid: CID, block: Uint8Array, options?): Promise~CID~
        +putMany(blocks: AsyncIterable, options?): AsyncIterable~CID~
        +get(cid: CID, options?): Promise~Uint8Array~
        +getMany(cids: AsyncIterable, options?): AsyncIterable~Pair~
        +delete(cid: CID, options?): Promise~void~
        +deleteMany(cids: AsyncIterable, options?): AsyncIterable~CID~
        +has(cid: CID, options?): Promise~boolean~
        +getAll(options?): AsyncIterable~Pair~
        +createSession(root: CID, options?): SessionBlockstore
    }

    class BlockStorageInit {
        <<interface>>
        +holdGcLock?: boolean
    }

    class Mortice {
        <<interface>>
        +readLock(): Promise~Function~
        +writeLock(): Promise~Function~
    }

    BlockStorage --> BlockStorageInit
    BlockStorage --> Mortice
    BlockStorage --|> Blocks
```

## Garbage Collection

### GC Process Flow

```mermaid
flowchart TD
    Start[Start GC]
    AcquireLock[Acquire Write Lock]
    GetAllBlocks[Get All Blocks]

    CheckPin{Is Block<br/>Pinned?}
    Skip[Skip Block]
    DeleteBlock[Delete Block]
    EmitProgress[Emit Progress Event]

    MoreBlocks{More<br/>Blocks?}

    ReleaseLock[Release Lock]
    End[End GC]

    Start --> AcquireLock
    AcquireLock --> GetAllBlocks
    GetAllBlocks --> CheckPin

    CheckPin -->|Yes| Skip
    CheckPin -->|No| DeleteBlock

    Skip --> MoreBlocks
    DeleteBlock --> EmitProgress
    EmitProgress --> MoreBlocks

    MoreBlocks -->|Yes| CheckPin
    MoreBlocks -->|No| ReleaseLock

    ReleaseLock --> End
```

### GC Events

```mermaid
classDiagram
    class GcEvents {
        <<enumeration>>
        helia:gc:deleted
        helia:gc:error
    }

    class GCOptions {
        <<interface>>
        +signal?: AbortSignal
        +onProgress?: Function
    }
```

## Helia Class Implementation

### Main Helia Class

```mermaid
classDiagram
    class Helia {
        +libp2p: Libp2p
        +blockstore: BlockStorage
        +datastore: Datastore
        +pins: Pins
        +logger: ComponentLogger
        +routing: Routing
        +getCodec: CodecLoader
        +getHasher: HasherLoader
        +dns: DNS
        +metrics?: Metrics
        -log: Logger

        +constructor(init: HeliaInit)
        +start(): Promise~void~
        +stop(): Promise~void~
        +gc(options?: GCOptions): Promise~void~
    }

    class Components {
        <<internal>>
        +libp2p: Libp2p
        +blockstore: Blockstore
        +datastore: Datastore
        +logger: ComponentLogger
        +blockBrokers: BlockBroker[]
        +routing: Routing
        +dns: DNS
        +metrics?: Metrics
        +getCodec: CodecLoader
        +getHasher: HasherLoader
    }

    Helia --> Components
    Helia --|> HeliaInterface
```

## Factory Functions

### createHelia Function

```mermaid
flowchart TD
    Start[createHelia]
    MergeDefaults[Merge with Default Config]
    CreateLibp2p{Libp2p<br/>Provided?}
    UseProvided[Use Provided Libp2p]
    CreateNew[Create New Libp2p]

    CreateComponents[Create Components]
    CreateRouting[Create Routing]
    CreateBlockBrokers[Create Block Brokers]
    CreatePins[Create Pins]
    CreateBlockStorage[Create BlockStorage]

    CreateHelia[Create Helia Instance]

    ShouldStart{Start<br/>Option?}
    StartHelia[Start Helia]
    Return[Return Helia]

    Start --> MergeDefaults
    MergeDefaults --> CreateLibp2p

    CreateLibp2p -->|Yes| UseProvided
    CreateLibp2p -->|No| CreateNew

    UseProvided --> CreateComponents
    CreateNew --> CreateComponents

    CreateComponents --> CreateRouting
    CreateRouting --> CreateBlockBrokers
    CreateBlockBrokers --> CreatePins
    CreatePins --> CreateBlockStorage
    CreateBlockStorage --> CreateHelia

    CreateHelia --> ShouldStart
    ShouldStart -->|true| StartHelia
    ShouldStart -->|false| Return
    StartHelia --> Return
```

## DAG Operations

### DAGWalker Interface

```mermaid
classDiagram
    class DAGWalker {
        <<interface>>
        +codec: number
        +walk(block: Uint8Array): Generator~CID~
    }
```

## Datastore Management

### Datastore Interface

```mermaid
classDiagram
    class Datastore {
        <<interface>>
        +has(key: Key): Promise~boolean~
        +get(key: Key): Promise~Uint8Array~
        +put(key: Key, value: Uint8Array): Promise~Key~
        +delete(key: Key): Promise~void~
        +query(query: Query): AsyncIterable~Pair~
        +batch(): Batch
        +open(): Promise~void~
        +close(): Promise~void~
    }

    class Key {
        +name: string
        +constructor(name: string)
        +toString(): string
        +toBuffer(): Uint8Array
    }

    class Query {
        <<interface>>
        +prefix?: string
        +filters?: Filter[]
        +orders?: Order[]
        +limit?: number
        +offset?: number
    }

    class Batch {
        <<interface>>
        +put(key: Key, value: Uint8Array): void
        +delete(key: Key): void
        +commit(): Promise~void~
    }

    Datastore --> Key
    Datastore --> Query
    Datastore --> Batch
```

## Network Session Management

### SessionBlockstore

```mermaid
classDiagram
    class SessionBlockstore {
        <<interface>>
        +has(cid: CID, options?): Promise~boolean~
        +get(cid: CID, options?): Promise~Uint8Array~
        +put(cid: CID, block: Uint8Array, options?): Promise~CID~
        +delete(cid: CID, options?): Promise~void~
        +getMany(cids: AsyncIterable~CID~, options?): AsyncIterable~Pair~
        +putMany(blocks: AsyncIterable~Pair~, options?): AsyncIterable~CID~
        +deleteMany(cids: AsyncIterable~CID~, options?): AsyncIterable~CID~
        +getAll(options?): AsyncIterable~Pair~
        +close(): void
    }

    class CreateSessionOptions {
        <<interface>>
        +minProviders?: number
        +maxProviders?: number
        +providers?: Array~PeerId | Multiaddr~
        +signal?: AbortSignal
        +onProgress?: Function
    }

    SessionBlockstore --> CreateSessionOptions
```

## DNS Resolution

### DNS Interface

```mermaid
classDiagram
    class DNS {
        <<interface>>
        +resolveTxt(domain: string): Promise~string[]~
        +resolveDnslink(domain: string): Promise~string~
        +resolve(domain: string): Promise~string~
    }
```

## Metrics Collection

### Metrics Interface

```mermaid
classDiagram
    class Metrics {
        <<interface>>
        +registerMetric(name: string, metric: Metric): void
        +registerMetricGroup(name: string, group: MetricGroup): void
        +unregisterMetric(name: string): void
        +unregisterMetricGroup(name: string): void
        +getMetric(name: string): Metric | undefined
        +getMetricGroup(name: string): MetricGroup | undefined
    }

    class Metric {
        <<interface>>
        +increment(value?: number): void
        +decrement(value?: number): void
        +reset(): void
        +timer(): Timer
    }

    class MetricGroup {
        <<interface>>
        +increment(label: string, value?: number): void
        +decrement(label: string, value?: number): void
        +reset(label?: string): void
        +timer(label: string): Timer
    }

    class Timer {
        <<interface>>
        +start(): void
        +stop(): number
    }

    Metrics --> Metric
    Metrics --> MetricGroup
    Metric --> Timer
    MetricGroup --> Timer
```

## Codec Management

### BlockCodec Interface

```mermaid
classDiagram
    class BlockCodec {
        <<interface>>
        +code: number
        +name: string
        +encode(value: T): Uint8Array
        +decode(bytes: Uint8Array): T
    }

    class CodecLoader {
        <<interface>>
        +load(code: number): Await~BlockCodec~
    }

    CodecLoader --> BlockCodec
```

## Hasher Management

### MultihashHasher Interface

```mermaid
classDiagram
    class MultihashHasher {
        <<interface>>
        +code: number
        +name: string
        +digest(input: Uint8Array): Promise~MultihashDigest~
    }

    class MultihashDigest {
        <<interface>>
        +code: number
        +size: number
        +digest: Uint8Array
        +bytes: Uint8Array
    }

    class HasherLoader {
        <<interface>>
        +load(code: number): Await~MultihashHasher~
    }

    MultihashHasher --> MultihashDigest
    HasherLoader --> MultihashHasher
```

## Libp2p Integration

### Libp2p Configuration

```mermaid
classDiagram
    class Libp2pOptions {
        <<interface>>
        +peerId?: PeerId
        +addresses?: AddressesOptions
        +transports?: Transport[]
        +streamMuxers?: StreamMuxer[]
        +connectionEncrypters?: ConnectionEncrypter[]
        +peerDiscovery?: PeerDiscovery[]
        +contentRouting?: ContentRouting[]
        +peerRouting?: PeerRouting[]
        +dht?: DHT
        +pubsub?: PubSub
        +relay?: RelayOptions
        +nat?: NATOptions
    }

    class DefaultLibp2pServices {
        <<interface>>
        +identify: Identify
        +ping: Ping
        +fetch: Fetch
        +autoNAT?: AutoNAT
        +dcutr?: DCUTR
        +dht?: KadDHT
        +pubsub?: PubSub
    }

    Libp2pOptions --> DefaultLibp2pServices
```

## Progress Events

### Event Types

```mermaid
classDiagram
    class ProgressEvent {
        <<interface>>
        +type: string
        +detail: T
    }

    class ProgressOptions {
        <<interface>>
        +onProgress?: Function
    }

    class CustomProgressEvent {
        +type: string
        +detail: T
        +constructor(type: string, detail: T)
    }

    CustomProgressEvent --|> ProgressEvent
    ProgressOptions --> ProgressEvent
```

## Error Handling

### Error Types

```mermaid
classDiagram
    class HeliaError {
        <<abstract>>
        +name: string
        +message: string
        +stack?: string
    }

    class BlockNotFoundError {
        +name: "BlockNotFoundError"
    }

    class PinNotFoundError {
        +name: "PinNotFoundError"
    }

    class InvalidParametersError {
        +name: "InvalidParametersError"
    }

    class AbortError {
        +name: "AbortError"
    }

    BlockNotFoundError --|> HeliaError
    PinNotFoundError --|> HeliaError
    InvalidParametersError --|> HeliaError
    AbortError --|> HeliaError
```

## Lifecycle Management

### Startable Interface

```mermaid
classDiagram
    class Startable {
        <<interface>>
        +start(): Promise~void~
        +stop(): Promise~void~
        +isStarted(): boolean
    }

    class LifecycleEvents {
        <<enumeration>>
        start
        started
        stop
        stopped
    }

    Startable --> LifecycleEvents
```

## Usage Flow

### Typical Application Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Helia as Helia
    participant BS as BlockStorage
    participant Pins as Pins
    participant Routing as Routing
    participant Network as Libp2p Network

    App->>Helia: createHelia(options)
    Helia->>Helia: Initialize components
    Helia->>Helia: start()

    App->>BS: put(cid, block)
    BS->>BS: Acquire read lock
    BS->>BS: Store block
    BS->>Network: Announce block
    BS-->>App: Return CID

    App->>Pins: add(cid)
    Pins->>Pins: Mark as pinned
    Pins-->>App: Success

    App->>BS: get(cid)
    BS->>BS: Check local store
    alt Block not found locally
        BS->>Routing: findProviders(cid)
        Routing->>Network: Query DHT
        Network-->>Routing: Provider list
        Routing-->>BS: Providers
        BS->>Network: Fetch block
        Network-->>BS: Block data
    end
    BS-->>App: Return block

    App->>Helia: gc()
    Helia->>BS: Acquire write lock
    Helia->>BS: Get all blocks
    loop For each block
        Helia->>Pins: isPinned(cid)
        alt Not pinned
            Helia->>BS: delete(cid)
        end
    end
    Helia->>BS: Release lock
    Helia-->>App: Complete
```

## Summary

Helia provides a comprehensive, modular IPFS implementation with:

### Core Features
- **Content-addressed storage** through CIDs and blocks
- **Distributed networking** via libp2p
- **Pin management** for content persistence
- **Garbage collection** for storage optimization
- **Flexible routing** for content and peer discovery
- **Session management** for optimized block retrieval
- **Extensible codec and hasher** support

### Key Design Principles
- **Modularity** - Components can be swapped and extended
- **Type Safety** - Full TypeScript support with detailed interfaces
- **Performance** - Session-based optimization, concurrent operations
- **Standards Compliance** - IPFS protocol compatibility
- **Developer Experience** - Clean API with progress events and error handling

### Integration Points
- **Storage Backends** - Pluggable blockstore and datastore
- **Network Transports** - Configurable libp2p stack
- **Block Brokers** - Multiple strategies for block retrieval
- **Routing Systems** - DHT, delegated routing, custom routers
- **Codec Support** - DAG-CBOR, DAG-JSON, custom codecs
- **Hasher Support** - SHA-256, SHA-512, custom hashers

This architecture enables building decentralized applications with content-addressed storage, peer-to-peer networking, and distributed data management capabilities.