# Call Graph

The main functions of the language server and how they call each other. Small utilities (path and URI conversions,
JSON builders, the `send*` helpers, name and type lookups used everywhere) are left out.

Solid arrows are direct calls. Dashed arrows are calls made later through a function that was registered, such as a
Restarter callback or a compiler hook. Dotted arrows labelled with a message are messages over the channel between the
front process and the worker.

## Front Process and Loading

The front process talks to the editor and forwards requests. Each load runs in a worker, which `Restarter.start` forks
and returns in, so the worker continues to `runWorker`.

```mermaid
flowchart LR
    subgraph Script["alusus_lsp.alusus"]
        run --> main
    end

    subgraph Front["Front process (server.alusus)"]
        start
        openClient
        closeClient
        handleClientInput
        handleClientMessage
        handleInitialize
        handleInitialized
        setProjectDir
        requestReload
        forwardRequest
        forwardQueuedRequests
        onLoadStarted
        onLoadFailed
        onWorkerStarted
        onWorkerExited
        onWorkerData
        publishAllDiagnostics
        publishDiagnostics
    end

    subgraph Restarter["Restarter"]
        R_start["Restarter.start"]
        R_addFd["Restarter.addFd"]
        R_send["Restarter.send"]
        R_requestRestart["Restarter.requestRestart"]
        R_stop["Restarter.stop"]
        R_ready["Restarter.ready"]
    end

    subgraph Worker["Worker (worker.alusus, analysis.alusus)"]
        runWorker
        prepareLoad
        analyzeProject
        preprocessUserBodies
        checkUserCode
        collectUserCode
        indexTree
        indexLocalization
        buildDiagnostics
        handleWorkerRequest
        collectNotice
        filterRootElement
    end

    main --> start
    start --> openClient
    start --> R_start
    start -->|in the worker| runWorker
    openClient --> R_addFd
    R_addFd -.-> handleClientInput
    handleClientInput --> handleClientMessage
    handleClientInput --> closeClient
    handleClientMessage --> handleInitialize
    handleClientMessage --> handleInitialized
    handleClientMessage --> forwardRequest
    handleClientMessage --> requestReload
    handleClientMessage --> closeClient
    handleInitialize --> setProjectDir
    handleInitialized --> publishAllDiagnostics
    handleInitialized --> requestReload
    requestReload --> R_requestRestart
    closeClient --> R_stop

    R_start -.-> onLoadStarted
    R_start -.-> onLoadFailed
    R_start -.-> onWorkerStarted
    R_start -.-> onWorkerExited
    R_start -.-> onWorkerData
    onLoadFailed --> forwardQueuedRequests
    onLoadFailed --> publishAllDiagnostics
    onWorkerStarted --> forwardQueuedRequests
    onWorkerExited --> forwardQueuedRequests
    onWorkerExited --> requestReload
    onWorkerData --> publishAllDiagnostics
    forwardQueuedRequests --> forwardRequest
    forwardRequest --> R_send
    publishAllDiagnostics --> publishDiagnostics

    runWorker --> prepareLoad
    runWorker --> analyzeProject
    runWorker --> R_ready
    runWorker --> buildDiagnostics
    runWorker --> handleWorkerRequest
    prepareLoad -.-> collectNotice
    prepareLoad -.-> filterRootElement
    analyzeProject --> preprocessUserBodies
    analyzeProject --> checkUserCode
    analyzeProject --> indexTree
    checkUserCode --> collectUserCode
    indexTree --> indexLocalization

    R_send -. "request" .-> handleWorkerRequest
    runWorker -. "workerReady, responses" .-> onWorkerData
```

`prepareLoad` registers `collectNotice` as the compiler's notice listener and `filterRootElement` as its root
execution filter, so they're called while `runWorker` imports the entry file.

## Requests in the Worker

`handleWorkerRequest` answers the requests the front process forwards, from the index that `analyzeProject` built.
`findMembers` and `renderExpression` also call themselves.

```mermaid
flowchart LR
    handleWorkerRequest --> handleHover
    handleWorkerRequest --> handleDefinition
    handleWorkerRequest --> handleCompletion
    handleWorkerRequest --> handleDocumentSymbol

    handleHover --> findTargetsAt
    handleHover --> describeElement
    handleDefinition --> findTargetsAt
    handleDefinition --> getElementLocation
    handleCompletion --> findEntryBefore
    handleCompletion --> parseCompletionPrefix
    handleCompletion --> findNamed
    handleCompletion --> findDefinition
    handleCompletion --> getMemberAccess
    handleCompletion --> detectMembersLang
    handleDocumentSymbol --> getDeclarationText
    handleDocumentSymbol --> makeDeclarationRange

    findTargetsAt --> findEntryAt
    findTargetsAt --> resolveIdentifier
    findTargetsAt --> resolveLocalization
    findTargetsAt --> getNamedDefinition
    findTargetsAt --> detectLang
    detectMembersLang --> detectLang

    resolveIdentifier --> resolveLink
    resolveLink --> findMembers
    resolveLink --> getMemberAccess
    findNamed --> findMembers
    getNamedDefinition --> findNamedDefinition
    findNamedDefinition --> findDefinition

    describeElement --> getDeclarationText
    describeElement --> getLocalizedDeclaration
    getMemberAccess --> getLocalizedDeclaration
    getLocalizedDeclaration --> getDeclarationText
    getLocalizedDeclaration --> renderDeclaration
    getLocalizedDeclaration --> translateKeywords
    renderDeclaration --> renderExpression
    renderDeclaration --> renderFunctionType
    renderFunctionType --> renderExpression
    renderExpression --> resolveIdentifier
    renderExpression --> getNamedDefinition
```
