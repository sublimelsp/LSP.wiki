### Sublime Text API

**Async:** There is no way to return completions to the editor asynchronously. Most ST plugins handle it by running the `auto_complete` command again once they have results.

**Items:** Returned in 'trigger' and 'replacement' pairs. `trigger` is found within current *word boundary* in the buffer and replaced with `replacement`, there is no API to customise how a chosen completion is applied.

**Completion detail:** VS Code has UI to present more details about a selected completion item. ST has no event to know which completion item is selected, so we cannot match this feature.

### Sublime Text 4

We now have sublime.CompletionList, a promise object allowing us to return completions asynchronously.
We can also run commands as completions.

### Language Server Protocol

**label:** If only present, can serve as both UI label and text to insert.

**insertText:** Deprecated because it suggested client implementation details (`con|` can receive insertText=`console`, and VS Code would insert `sole` only.

**textEdit:** Also can contain characters before the cursor. With Sublime's completion api, we do not apply textEdits but simply trim the relevant part for use in the `replacement` field.


### History

https://github.com/tomv564/LSP/issues/294

Problem: Powershell: `$tr|` became `$$true` and `$env:U` becomes `$env:$env:USERPROFILE`

Solution: Optional support for extracting `replacement` from textEdit.

https://github.com/tomv564/LSP/issues/368

Problem: In clangd, ` co|` becomes `const`, dropping the leading space, because clangd adds leading spaces to `label`. 

Solution: Use same value (label|insertText|textEdit) for both `trigger` and `replacement`.

https://github.com/tomv564/LSP/issues/547

Problem: (Pyls) `trigger` from insertText with snippet content makes for noisy completion UI.

Solution: use filterText as preferred `trigger`, never `insertText`.
`prefer_label_over_filter_text=False`


https://github.com/tomv564/LSP/issues/536

Problem: (Metals) replacement of `override def myFunction` when typing `def myF|`

Solution: apply textEdit fully instead of extracting `replacement` from it.

https://github.com/tomv564/LSP/pull/559

Problem: Powershell `$Env:U|` becomes `USER` because `trigger` is filterText, need to set `prefer_label_over_filter_text` to True





