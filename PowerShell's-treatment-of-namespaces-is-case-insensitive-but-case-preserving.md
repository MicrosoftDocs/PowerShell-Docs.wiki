https://github.com/MicrosoftDocs/PowerShell-Docs/issues/3119

As a general principle, PowerShell is as case insensitive as possible while preserving case and not breaking the underlying OS.

In the case of the Unix filesystem manipulation and environmental variables - these directly affect the underlying OS and integration with other tools so we have to be case sensitive.

In the case of PowerShell variable names - there is no interaction between them and the underlying OS so we should be case insensitive.

Module **names** present a special overlapping case.

- There is a strong mapping to a foldername, which can be case-sensitive in the underlying OS
- However, the module **name** is a pure PowerShell concept.

Module **names** should be case insensitive but the **path** to the module can be case-sensitvie depending on the underlying filesystem. Importing two modules with the same case-insensitive name has the same behavior as when you import two modules with the same name from different paths.