Copied from https://github.com/MicrosoftDocs/PowerShell-Docs/issues/4868

Developers who are accustomed to compiled .NET languages should know that PowerShell exhibits different behavior.
As detailed in https://github.com/PowerShell/PowerShell/issues/10655, PowerShell doesn't call a type's true indexer (implemented as a parameterized `.Item` property) for types that implement the generic `IDictionary<TKey, TValue>` interface - instead, when given a key, it quietly tests that key's existence with `TryGetValue()` and returns `$null` if it doesn't exist (irrespective of the effective strict mode).

By contrast, if you call the type's true indexer _directly_, via `.Item(<key>)`, an exception may be thrown (note that _in C#_ using `[...]` would also throw the exception).

The following snippet illustrates the difference.

```powershell
PS> [Collections.Generic.Dictionary[string, int]]::new()['nosuchkey']
# No output ($null)

PS> [Collections.Generic.Dictionary[string, int]]::new().Item('nosuchkey')
Exception getting "Item": "The given key 'nosuchkey' was not present in the dictionary."
At line:1 char:1
+ [Collections.Generic.Dictionary[string, int]]::new().Item('nosuchkey' ...
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
+ CategoryInfo          : NotSpecified: (:) [], GetValueInvocationException
+ FullyQualifiedErrorId : ExceptionWhenGetting
```


