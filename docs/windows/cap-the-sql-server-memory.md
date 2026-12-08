# Cap The Sql Server Memory

```
EXEC sp_configure 'show advanced options', 1
RECONFIGURE WITH OVERRIDE

EXEC sp_configure 'max server memory (MB)', 2048
RECONFIGURE WITH OVERRIDE

EXEC sp_configure 'show advanced options', 0
RECONFIGURE WITH OVERRIDE
```

https://serverfault.com/questions/93789/sql-server-slowly-hogging-ram-where-do-i-start-to-optimise?utm_source=chatgpt.com
