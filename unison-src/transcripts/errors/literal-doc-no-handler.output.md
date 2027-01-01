# literal-doc-no-handler: a bare Doc2 form with no handler

Phase 6 (`tlm/doc-literal-migration-plan.md` §9 item 6, decision
D10): the built-in Doc parser is gone, so a bare `{{...}}` form
in a `Doc2` position with no registered `Doc2` handler is a
hard expansion error at the form span naming the future home
of the provider library. Only `builtins.mergeio` is loaded
here (which provides the `Doc2` type but no provider).

``` ucm :hide
scratch/main> builtins.mergeio
```

``` unison
orphanDoc : Doc2
orphanDoc = {{Hello **world**}}
```

🛑

The transcript failed due to an error in the stanza above. The error is:

``` 
Literal expansion failed: {{...}}: no handler for Doc2: run
install.lib @unison/doc (at line 2, columns 13-32)
```
