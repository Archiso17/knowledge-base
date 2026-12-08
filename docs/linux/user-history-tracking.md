# User History Tracking

```bash

##History Track
export HISTTIMEFORMAT="%d/%m/%y %T "
export PROMPT_COMMAND="history 1|logger -t cmd_log -p user.notice"
export PROMPT_COMMAND='if [ "$(id -u)" -ne 999 ]; then echo "$(whoami) $(pwd) $(history 1)" >> /tmp/history.log; fi'
##EOF

touch /tmp/.history.log
chmod 777 /tmp/.history.log
chattr +a /tmp/.history.loog
```
