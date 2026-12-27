# Symbol Server

Set the env variable before starting WinDbg from that PowerShell session:

```powershell
$env:_NT_SYMBOL_PATH = 'srv*C:\Symbols*https://msdl.microsoft.com/download/symbols'
```

Use `.sympath` to replace the symbol path (in an existing debugger session) or `.sympath+` to append to it. Then use `.reload /f <module>` to load symbols immediately.

```c
.sympath srv*C:\Symbols*https://msdl.microsoft.com/download/symbols
```
