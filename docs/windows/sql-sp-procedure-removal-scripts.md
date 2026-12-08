# SQL SP Procedure Removal Scripts

```sql
DECLARE @procedureName NVARCHAR(MAX)  
DECLARE @sql NVARCHAR(MAX)  
  
DECLARE cur CURSOR FOR  
SELECT name   
FROM sys.procedures  
  
OPEN cur  
FETCH NEXT FROM cur INTO @procedureName  
  
WHILE @@FETCH_STATUS = 0  
BEGIN  
    SET @sql = 'DROP PROCEDURE [' + @procedureName + ']'  
    PRINT @sql  -- Print the statement for review  
    EXEC sp_executesql @sql  
  
    FETCH NEXT FROM cur INTO @procedureName  
END  
  
CLOSE cur  
DEALLOCATE cur
```
