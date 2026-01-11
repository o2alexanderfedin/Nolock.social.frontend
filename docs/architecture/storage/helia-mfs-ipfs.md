# Helia MFS (Mutable File System) API Documentation

## Overview

Helia MFS provides a mutable file system abstraction on top of IPFS through the `@helia/mfs` package. It allows working with files and directories in a familiar, POSIX-like manner while maintaining the content-addressed nature of IPFS underneath.

## Architecture Overview

```mermaid
graph TB
    Application[Application Layer]
    MFS[MFS Interface]
    UnixFS[UnixFS Layer]
    Blockstore[Blockstore]
    Datastore[Datastore]
    IPFS[IPFS Network]

    Application --> MFS
    MFS --> UnixFS
    MFS --> Datastore
    UnixFS --> Blockstore
    Blockstore --> IPFS

    Datastore -.->|Stores root CID| RootCID[Root CID]
    MFS -.->|Updates| RootCID
```

## Core Interfaces

### MFS Interface

The main interface for interacting with the mutable file system.

```mermaid
classDiagram
    class MFS {
        <<interface>>
        +writeBytes(bytes: Uint8Array, path: string, options?: WriteOptions): Promise~void~
        +writeByteStream(bytes: ByteStream, path: string, options?: WriteOptions): Promise~void~
        +cat(path: string, options?: CatOptions): AsyncIterable~Uint8Array~
        +chmod(path: string, mode: number, options?: ChmodOptions): Promise~void~
        +cp(source: CID|string, destination: string, options?: CpOptions): Promise~void~
        +ls(path?: string, options?: LsOptions): AsyncIterable~UnixFSEntry~
        +mkdir(path: string, options?: MkdirOptions): Promise~void~
        +rm(path: string, options?: RmOptions): Promise~void~
        +stat(path: string, options?: StatOptions): Promise~Stats~
        +touch(path: string, options?: TouchOptions): Promise~void~
    }
```

### Component Interfaces

```mermaid
classDiagram
    class MFSComponents {
        <<interface>>
        +blockstore: Blockstore
        +datastore: Datastore
    }

    class MFSInit {
        <<interface>>
        +key?: string
    }

    class Blockstore {
        <<interface>>
        +get(cid: CID): Promise~Block~
        +put(cid: CID, block: Uint8Array): Promise~void~
        +has(cid: CID): Promise~boolean~
    }

    class Datastore {
        <<interface>>
        +get(key: Key): Promise~Uint8Array~
        +put(key: Key, value: Uint8Array): Promise~void~
        +has(key: Key): Promise~boolean~
        +delete(key: Key): Promise~void~
    }

    MFSComponents --> Blockstore
    MFSComponents --> Datastore
```

## File System Operations

### Write Operations

```mermaid
sequenceDiagram
    participant App as Application
    participant MFS as MFS Layer
    participant UnixFS as UnixFS Layer
    participant BS as Blockstore
    participant DS as Datastore

    App->>MFS: writeBytes(data, "/file.txt")
    MFS->>UnixFS: addBytes(data)
    UnixFS->>BS: Store blocks
    UnixFS-->>MFS: Return CID
    MFS->>MFS: Update directory structure
    MFS->>DS: Store new root CID
    MFS-->>App: Success
```

### Read Operations

```mermaid
sequenceDiagram
    participant App as Application
    participant MFS as MFS Layer
    participant DS as Datastore
    participant UnixFS as UnixFS Layer
    participant BS as Blockstore

    App->>MFS: cat("/file.txt")
    MFS->>DS: Get root CID
    DS-->>MFS: Root CID
    MFS->>MFS: Walk path to file
    MFS->>UnixFS: cat(fileCID)
    UnixFS->>BS: Get blocks
    BS-->>UnixFS: Block data
    UnixFS-->>MFS: File chunks
    MFS-->>App: AsyncIterable<Uint8Array>
```

## Options and Types

### Option Interfaces

```mermaid
classDiagram
    class WriteOptions {
        <<interface>>
        +mode?: number
        +mtime?: Mtime
        +cidVersion?: Version
        +chunker?: string
        +rawLeaves?: boolean
        +onProgress?: Function
    }

    class CatOptions {
        <<interface>>
        +offset?: number
        +length?: number
        +onProgress?: Function
        +signal?: AbortSignal
    }

    class LsOptions {
        <<interface>>
        +extended?: boolean
        +onProgress?: Function
        +signal?: AbortSignal
    }

    class MkdirOptions {
        <<interface>>
        +mode?: number
        +mtime?: Mtime
        +force?: boolean
        +cidVersion?: Version
    }

    class RmOptions {
        <<interface>>
        +force?: boolean
        +recursive?: boolean
        +signal?: AbortSignal
    }

    class StatOptions {
        <<interface>>
        +extended?: boolean
        +signal?: AbortSignal
    }
```

### Return Types

```mermaid
classDiagram
    class UnixFSEntry {
        <<interface>>
        +type: string
        +name: string
        +path: string
        +cid: CID
        +size: bigint
        +mode?: number
        +mtime?: Mtime
    }

    class FileStats {
        <<interface>>
        +type: "file"
        +cid: CID
        +size: number
        +cumulativeSize: number
        +blocks: number
        +mode?: number
        +mtime?: Mtime
    }

    class DirectoryStats {
        <<interface>>
        +type: "directory"
        +cid: CID
        +size: number
        +cumulativeSize: number
        +blocks: number
        +mode?: number
        +mtime?: Mtime
    }

    class Mtime {
        <<interface>>
        +secs: number
        +nsecs?: number
    }

    FileStats --|> Stats
    DirectoryStats --|> Stats
    UnixFSEntry --> CID
    UnixFSEntry --> Mtime
```

## Internal Architecture

### DefaultMFS Class

The implementation class that provides MFS functionality.

```mermaid
classDiagram
    class DefaultMFS {
        -components: MFSComponents
        -unixfs: UnixFS
        -root?: CID
        -key: Key

        +constructor(components: MFSComponents, init?: MFSInit)
        -getRootCID(): Promise~CID~
        -walkPath(root: CID, path: string, opts: WalkPathOptions): Promise~PathEntry[]~
        -persistPath(path: PathEntry[], options?: CpOptions): Promise~CID~
        -ensurePathExists(path: string, options?: StatOptions): Promise~void~
        -ensurePathDoesNotExist(path: string, options?: StatOptions): Promise~void~
        -pathExists(path: string, options?: StatOptions): Promise~boolean~
    }

    class PathEntry {
        <<interface>>
        +cid: CID
        +name: string
        +unixfs?: IPFSUnixFS
    }

    class WalkPathOptions {
        <<interface>>
        +createMissingDirectories: boolean
        +finalSegmentMustBeDirectory: boolean
        +signal?: AbortSignal
    }

    DefaultMFS ..> PathEntry
    DefaultMFS ..> WalkPathOptions
    DefaultMFS --|> MFS
```

## Path Resolution

### Path Walking Algorithm

```mermaid
flowchart TD
    Start[Start: walkPath]
    CheckAbs{Path absolute?}
    Error1[Throw: Path must be absolute]
    GetRoot[Get root CID stats]
    InitOutput[Initialize output array]
    SplitPath[Split path into segments]

    LoopStart{More segments?}
    GetSegment[Get next segment]
    TryStat[Try to stat segment]
    StatSuccess{Stat successful?}
    AddToOutput[Add to output]

    CreateDir{Create missing<br/>directories?}
    CreateNewDir[Create new directory]
    ThrowError[Throw: DoesNotExistError]

    CheckLastSeg{Last segment must<br/>be directory?}
    IsDir{Is directory?}
    ThrowNotDir[Throw: NotADirectoryError]
    ReturnOutput[Return output array]

    Start --> CheckAbs
    CheckAbs -->|No| Error1
    CheckAbs -->|Yes| GetRoot
    GetRoot --> InitOutput
    InitOutput --> SplitPath
    SplitPath --> LoopStart

    LoopStart -->|Yes| GetSegment
    LoopStart -->|No| CheckLastSeg

    GetSegment --> TryStat
    TryStat --> StatSuccess
    StatSuccess -->|Yes| AddToOutput
    StatSuccess -->|No| CreateDir

    CreateDir -->|Yes| CreateNewDir
    CreateDir -->|No| ThrowError
    CreateNewDir --> AddToOutput

    AddToOutput --> LoopStart

    CheckLastSeg -->|Yes| IsDir
    CheckLastSeg -->|No| ReturnOutput
    IsDir -->|Yes| ReturnOutput
    IsDir -->|No| ThrowNotDir
```

## Usage Patterns

### File Operations Flow

```mermaid
graph LR
    subgraph Write Operations
        WB[writeBytes] --> UFS1[UnixFS.addBytes]
        WBS[writeByteStream] --> UFS2[UnixFS.addByteStream]
        UFS1 --> CP1[cp to path]
        UFS2 --> CP2[cp to path]
        CP1 --> CHMOD[chmod if mode]
        CP2 --> CHMOD
        CHMOD --> TOUCH[touch if mtime]
    end

    subgraph Directory Operations
        MKDIR[mkdir] --> CHK1[Check exists]
        CHK1 --> WALK1[Walk parent path]
        WALK1 --> ADD[Add directory]
        ADD --> PERSIST[Persist path]
    end

    subgraph Copy Operations
        COPY[cp] --> SRC{Source is path?}
        SRC -->|Yes| STAT[Stat source]
        SRC -->|No| CHK2[Check destination]
        STAT --> CHK2
        CHK2 --> WALK2[Walk parent]
        WALK2 --> APPEND[Append source]
        APPEND --> PERSIST2[Persist path]
    end
```

## Error Handling

### Error Types

```mermaid
classDiagram
    class AlreadyExistsError {
        <<error>>
        +message: string
        +name: "AlreadyExistsError"
    }

    class DoesNotExistError {
        <<error>>
        +message: string
        +name: "DoesNotExistError"
    }

    class InvalidParametersError {
        <<error>>
        +message: string
        +name: "InvalidParametersError"
    }

    class NotADirectoryError {
        <<error>>
        +message: string
        +name: "NotADirectoryError"
    }

    Error <|-- AlreadyExistsError
    Error <|-- DoesNotExistError
    Error <|-- InvalidParametersError
    Error <|-- NotADirectoryError
```

## Factory Function

### MFS Creation

```mermaid
sequenceDiagram
    participant App as Application
    participant Factory as mfs()
    participant MFS as DefaultMFS
    participant UnixFS as unixfs()
    participant DS as Datastore

    App->>Factory: mfs(helia, init)
    Factory->>MFS: new DefaultMFS(helia, init)
    MFS->>UnixFS: unixfs(components)
    MFS->>DS: Setup key for root CID
    Note over MFS: Default key: /locals/filesroot
    Factory-->>App: MFS instance
```

## Key Features

### Content Addressing
- All files and directories are content-addressed using CIDs
- Changes create new CIDs while preserving immutability
- Root CID tracks the current state of the entire file system

### Path-based Navigation
- Absolute paths required (must start with `/`)
- Unix-style path traversal
- Support for nested directory structures

### Atomic Updates
- Each operation updates the root CID atomically
- Changes are persisted to the datastore
- Rollback possible by reverting to previous root CID

### Streaming Support
- Large files handled through streaming interfaces
- Memory-efficient processing with AsyncIterable
- Progress events for long-running operations

### Permissions and Metadata
- Unix-style permissions (mode)
- Modification time (mtime) support
- Preserves metadata through operations

## Integration with UnixFS

The MFS layer builds on top of UnixFS, which provides:
- Content chunking and DAG building
- Directory and file representation
- Metadata storage
- Import/export functionality

```mermaid
graph TB
    subgraph MFS Layer
        MFS_API[MFS API]
        Path_Resolution[Path Resolution]
        State_Management[State Management]
    end

    subgraph UnixFS Layer
        File_Operations[File Operations]
        Directory_Operations[Directory Operations]
        DAG_Building[DAG Building]
        Metadata_Handling[Metadata Handling]
    end

    subgraph Storage Layer
        Blockstore[Blockstore]
        Datastore[Datastore]
    end

    MFS_API --> Path_Resolution
    Path_Resolution --> State_Management
    State_Management --> File_Operations
    State_Management --> Directory_Operations

    File_Operations --> DAG_Building
    Directory_Operations --> DAG_Building
    DAG_Building --> Metadata_Handling

    Metadata_Handling --> Blockstore
    State_Management --> Datastore
```

## Summary

Helia MFS provides a powerful mutable file system abstraction over IPFS that:
- Maintains immutability through content addressing
- Provides familiar POSIX-like operations
- Supports streaming for efficient memory usage
- Handles permissions and metadata
- Enables atomic updates through root CID management
- Integrates seamlessly with the broader Helia/IPFS ecosystem

The API is designed to be intuitive for developers familiar with traditional file systems while preserving the benefits of content-addressed storage.