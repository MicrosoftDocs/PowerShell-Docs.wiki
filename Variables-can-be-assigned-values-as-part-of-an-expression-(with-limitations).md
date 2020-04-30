PowerShell allows you to use assignments as part of expressions by enclosing the assignment in
`(...)`, which passes the assigned value through. For example:

```powershell
# In an `if` conditional
if ($foo = Get-Item /) { "$foo exists" }  # -> "C:\ exists"

# Property access
($profileFile = Get-Item $PROFILE).LastWriteTime 

# You can even *assign* to such expressions.
($profileFile = Get-Item $PROFILE).LastWriteTime = Get-Date
```

> [!NOTE]
> While this syntax is allowed, its use should be discouraged. There are cases where this does not
> work and the intent of the code author can be confusing to other code reviewers.

## Limitations

The assignment case doesn't always work. When it doesn't work, the assignment is discarded.

In short:

- If you create an instance of a _mutable_ value type (which isn't common) and attempt to both save
  the instance in a variable and modify one of its properties in the same expression, the assignment
  is discarded.

  ```powershell
  Add-Type 'public struct Foo { public int x; }' # create mutable value type
  # Create an instance, store it in a variable, and try to modify its property.
  ($var = [Foo]::new()).x = 1 # This assignment is effectively IGNORED.
  $var.x # -> !! 0 
  ```

  You can't return a reference to the value, that's the difference. `($var = [Foo]::new())` is
  basically sugar for `$($var = [Foo]::new(); $var)`. You're no longer performing a member access on
  the variable you're performing a member access on the variable's output, which is a copy.

- The workaround is to create the instance and save it in a variable first, and then assign to the
  property via the variable:

  ```powershell
  Add-Type 'public struct Foo { public int x; }' # create mutable value type
  # Create an instance and store it in a variable first
  $var = [Foo]::new()
  # ... and then modify its property via the variable.
  $var.x = 1 # OK
  $var.x # -> 1
  ```

### References

- Technical background [PowerShell#12411](https://github.com/PowerShell/PowerShell/issues/12411#issuecomment-619065783)
- [PowerShell-Docs#5834](https://github.com/MicrosoftDocs/PowerShell-Docs/issues/5834)
- [PowerShell-Docs#5833](https://github.com/MicrosoftDocs/PowerShell-Docs/issues/5833)
