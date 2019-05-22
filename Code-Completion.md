### Sublime Text API

**Async:** There is no way to return completions to the editor asynchronously. Most ST plugins handle it by running the `auto_complete` command again once they have results.

**Items:** Returned in 'trigger' and 'replacement' pairs. `trigger` is found within current *word boundary* in the buffer and replaced with `replacement`, there is no API to customise how a chosen completion is applied.

**Completion detail:** VS Code has UI to present more details about a selected completion item. ST has no event to know which completion item is selected, so we cannot match this feature.

### Language Server Protocol

**label:** If only present, can serve as both UI label and text to insert.

**insertText:** Deprecated because it suggested client implementation details (`con|` can receive insertText=`console`, and VS Code would insert `sole` only.

**textEdit:** Also can contain characters before the cursor. With Sublime's completion api, we do not apply textEdits but simply trim the relevant part for use in the `replacement` field.


### Issues

https://github.com/tomv564/LSP/issues/294
Argued: `$tr|` became `$$true` and `$env:U` becomes `$env:$env:USERPROFILE`
Result: Optional support for textEdit.


