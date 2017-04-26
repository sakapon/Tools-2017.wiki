PowerShell:

```
Get-EventLog System -After 2017/03/01 | Where-Object {$_.InstanceId -eq 7001 -or $_.InstanceId -eq 7002} | Select-Object EntryType,TimeGenerated,Source,InstanceId,Category,Message | Export-Csv -Encoding UTF8 -NoTypeInformation EventLog.csv
```
