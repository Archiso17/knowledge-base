#issue : error response from daemon received unexpected http status 503 service unavailable in docker : while docker compose up -d command

```bash
# what images is compose actually trying to pull?
docker compose config --images

# is a registry mirror configured? (a dead mirror returns 503 instantly)
docker info | grep -iA3 'registry mirror'

# what does the daemon say the failing URL was?
sudo journalctl -u docker --since "30 min ago" | grep -iE '503|retrying|download failed'
```
