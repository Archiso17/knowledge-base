# Remove Files Older Than 7days

```bash
find . -type d -mtime +7 -print | xargs rm -rf  # to remove the files which is older than 7 days
find . -type d -mtime +7 -print | xargs du -sch # to get the total size of the files older than 7 days
```
