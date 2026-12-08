# Configure Terminal Session Recording And Tlog In Rhel

command:
yum install -y cockpit-session-recording tlog

journalctl -o verbose | grep -P "\"rec\".*?\,"

tlog-play -r journal -M TLOG_REC=$(journalctl -o verbose | grep -P "\"rec\".*?\." | cut -d, -f3 | cut -d: -f2 | head -n 1 | sed -e s/\"//g)
