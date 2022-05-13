The following is an aggregation of information about using `Invoke-Expression`.

`Invoke-Expression` should be a _last resort_, and in most scenarios safer and more robust
alternatives are available.

Stack Overflow is riddled with examples of `Invoke-Expression` misuse.

- As a matter of habit, always consider a different (usually more robust and secure) solution first.

- If you do find that `Invoke-Expression` is your only choice, carefully consider the security
  implications: if a string from an (untrusted) outside source (e.g., user input) is passed directly
  to `Invoke-Expression`, arbitrary commands may be executed.

Take a look at the JS documentation for comparison: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval.

There are probably a few layers of "I want to use Invoke-Expression":

- Trivially preventable: `cat ./file.ps1 | iex`.

  Cases where it's simpler to redirect PowerShell to execute something naturally. In these cases, a
  script or code will already exist in file or AST form, and it's just a matter of dot-sourcing it.
  The principle here is that you should write a script with parameters and invoke it directly
  instead of using `iex` on a string.

- Obscure to prevent: things like dynamically defining functions (still requires
  `[scriptblock]::Create()`) and the reason to prevent is performance not security.

  These are cases where it's easy to hit an API from the language but not from code. So for example
  it's easy to define a function in script, but hard to write script that calls the function
  definition API.

- Somewhat legitimate: uses that we shouldn't encourage but which do make life simpler.
  `iwr https://notmaliciouscode.com/assets/script.ps1 | iex` types of things.

  These should be interactive only.

- Legitimate: I can't think of anything beyond testing.

  We test for parse errors in PowerShell/PowerShell using `iex` because that's the only way to turn
  a parse-time error into a runtime one. I would imagine a similar trick works with class
  definitions in PowerShell, but in that case, the thing should be a file that's dot-sourced.

- _Rare_ examples of justifiable (safe) use of `Invoke-Expression`

  - Creating PSv5+ custom classes *dynamically*:
    - [so that the class can be used in a remote session](https://stackoverflow.com/a/59923349/45375)
    - [so that the set of properties can be created based on conditions at runtime](https://stackoverflow.com/a/49117370/45375)
  - Using `Invoke-Expression` in combination with `Write-Output`:
    - To [parse a string with embedded quoting](https://stackoverflow.com/a/51229037/45375), _with extra precautions_
    - To [parse command lines stored in a file](https://stackoverflow.com/a/60328737/45375), _if trusted_

Despite the legitimacy of some use cases, I think they're as rare as hens' teeth and we shouldn't
list them; dynamically creating classes or executing output from a command are, even without
`Invoke-Expression`, things users should only be doing as a last resort.

PowerShell testing PowerShell has a reason for `Invoke-Expression`, and as an interpreted language,
it really must have a way to dynamically run itself. But there's really no good reason to use it in
a deployed scenario. In the dynamic class scenario I would say "use PSCustomObjects". In the execute
output scenario, I would say "carefully parse or construct the command" (ideally with
`[parser]::ParseInput()`) so that injection is much much harder.

## References

- https://stackoverflow.com/a/51252636/45375
- [Invoke-Expression Considered Harmful](https://devblogs.microsoft.com/powershell/invoke-expression-considered-harmful/)
- https://github.com/MicrosoftDocs/PowerShell-Docs/issues/4897
- https://github.com/MicrosoftDocs/PowerShell-Docs/issues/2679
- https://github.com/PowerShell/PowerShell/issues/11662 - see comments for updated feedback
