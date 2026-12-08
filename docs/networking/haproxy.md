# Haproxy

```bash
#Global parameter
stats socket /var/run/haproxy.sock mode 660 level admin 
```

```bash
#Backend Parameter
backend web09_server
    stick-table type ip size 1m expire 30s store http_req_rate(10s),conn_rate(10s),conn_cur
    http-request track-sc0 src
    server web09 10.115.1.245:80 check observe layer7

```

```to oberrve the stick table counter
watch -n 1 "echo "show table web01_server" | socat stdio /var/run/haproxy.sock"
```
