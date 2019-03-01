## Server

`Server` is the basic class allow you to start a server easily.

|prop|type|descripton|
|---|---|---|
|ip|string|ip address that server listen|
|port|number|port that server listen|
|_server|asnyc function*|which is using in HTTP in `deno` to get every req|


|method|type|description|
|---|---|---|
|start|async () => void|start the server|
|setController|(async (context) => void) => void|to set controller in server|
|addProcess|(async (context) => void) => void|add process in server|

