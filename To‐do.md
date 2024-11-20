1. Max size for message to webhook is 28KB. Check size of JSON payload before sending and throw warning

```PowerShell
$json = get-Service | select Name, DisplayName, Status | ConvertTo-Json -Depth 10
[System.Text.Encoding]::UTF8.GetByteCount($json) / 1KB
```

`33,263671875`