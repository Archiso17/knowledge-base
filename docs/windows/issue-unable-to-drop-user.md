# Issue   Unable To Drop User

To View the login User
```SQL
SELECT
    session_id,
    login_name,
    host_name,
    program_name,
    client_net_address
FROM sys.dm_exec_sessions
WHERE login_name = 'User-to-find';
```

To kill the session 
```SQL
kill <SESSION_ID>
```

To drop User
```SQL
drop LOGIN [<User>];
```
