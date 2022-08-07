## Text Document Capabilities

- ✅ synchronization
    - ✅ didOpen
    - ✅ didChange
        - ✅ Full text sync
        - ✅ Incremental text sync
    - ✅ willSave
    - ✅ willSaveWaitUntil
    - ✅ didSave
        - ✅ Include text
    - ✅ didClose
- ✅ completion
    - ✅ snippet support
    - ❌ commit characters support
    - ✅ documentation (both static and from completionItem/resolve)
    - ✅ deprecated support
    - ❌ preselect support
    - ✅ tag support
    - ❌ insertReplace support [#1413](https://github.com/sublimelsp/LSP/issues/1413), [#1809](https://github.com/sublimelsp/LSP/pull/1809)
    - ✅ resolve support (detail, documentation, additionalTextEdits)
    - ✅ insertText
    - ✅ labelDetails support
    - ❌ context support
    - ✅ textEdit
    - ❌ prefix filter textEdit
    - ✅ Run command after inserting completion
- ✅ hover
- ✅ signatureHelp
    - ✅ context support
- ✅ declaration
    - ✅ link support
- ✅ definition
    - ✅ link support
- ✅ typeDefinition
    - ✅ link support
- ✅ implementation
    - ✅ link support
- ✅ references
- ✅ documentHighlight
- ✅ documentSymbol
- ✅ codeAction
    - ✅ resolve
- ✅ codeLens (*only when backed by a helper package*)
- ✅ documentLink
    - ✅ resolve
- ✅ colorProvider
    - ❌ color picker [#1291](https://github.com/sublimelsp/LSP/issues/1291)
- ✅ formatting
- ✅ rangeFormatting
- ❌ onTypeFormatting
- ✅ rename
- ✅ publishDiagnostics
- ❌ foldingRange [sublimehq/sublime_text#3389](https://github.com/sublimehq/sublime_text/issues/3389)
- ✅ selectionRange
- ❌ linkedEditingRange
- ❌ callHierarchy [#1429](https://github.com/sublimelsp/LSP/issues/1429)
- ✅ semanticTokens ([sublimehq/sublime_text#817](https://github.com/sublimehq/sublime_text/issues/817))
- ❌ typeHierarchy
- ❌ inlineHint [#1746](https://github.com/sublimelsp/LSP/issues/1746)
- ❌ diagnostic (Pull Diagnostics)

## Workspace Capabilities

- ✅ applyEdit
- ✅ workspaceEdit
    - ✅ documentChanges
    - ❌ resourceOperations
    - ❌ failureHandling
- ✅ didChangeConfiguration
- ❌ didChangeWatchedFiles [#892](https://github.com/sublimelsp/LSP/issues/892), [sublimehq/sublime_text#2669](https://github.com/sublimehq/sublime_text/issues/2669)
- ✅ symbol
- ✅ executeCommand
- ✅ workspaceFolders
- ✅ configuration
- ✅ semanticTokens (refresh)
- ✅ codeLens (refresh)
- ❌ fileOperations
- ❌ inlayHint (refresh)
- ❌ diagnostics (workspace diagnostic request)

## Window Capabilities

- ✅ workDoneProgress
    - ✅ create
    - ❌ cancel
- ✅ showMessage
- ✅ showDocument

## Dynamic Registration

✅ Fully implemented
