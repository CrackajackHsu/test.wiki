### Data Stream
```
+------------------------------------+       +--------------------------------+
|PaaS  A                             |       |             PaaS  B            |
|                                    |       |                                |
|                                    |       |                                |
|                                    |       |                                |
|                                    |       |                                |
+----------------+-----+ ------------+       +-------------+-----+------------+
                 | WAN |                                   | WAN |
                 |     |                                   |     |
                 |     |                                   |     |
                 |     |                                   |     |
                 |     |                                   |     |
                 |     |                                   |     |
                 |     |                                   |     |
                 |     |                                   |     |
        +--------+-----v-------+                  +--------+-----+------+
        |Adapter A             |                  |   Adapter B         |
        |                      |                  |                     |
        |                      |                  |                     |
        +--^-------------------+                  +----+-----^----------+
           |                                           |
           |                                           |
           |                                           |
           |                                           |
           |                                           |
 +---------+-------------------------------------------v----------------------+
 | LAN                                                                        |
 +--------------------+------------------------------------+------------------+
                      |                                    |
                      |                                    |
 +----------+         |                                    |
 | module   |     +---+---------------+        +-----------+----------+
 |          +-----> Access(Blocker)+1 |        |Access(Blocker)+2     |
 +----------+     |                   |        |                      |
                  |                   |        |                      |
 +----------+     |                   |        |                      |
 |          +----->                   |        |                      |
 | module   |     +--+--------------+-+        +-------+--+-----------+
 +----------+        |              |                  |  |
                     |              |                  |  |
                     |              |                  |  |
                     |              |                  |  |
                     |              |                  |  |
                     |              |                  |  |
                     |              |                  |  |
                     |              |                  |  |
                 +---v------+  +----v-----+        +---v--+--------+
                 |          |  | sensor   |        |               |
                 | sensor   |  |          |        | controller    |
                 +----------+  +----------+        |               |
                                                   |               |
                                                   +---+---------^-+
                                                       |         |
                                                       |         |
                                                   +---v----+  +-+-------+
                                                   | sensor |  | module  |
                                                   +--------+  +---------+

```
### Role
Access(Client) -> Adapter(Server)

### Protocol
1. [CONNECT] GET
- - Request 
```
{
    "name":"ACCESS_NAME",
    "callback_url":"URL", 
    "device":[
        {
            "type":"TYPEA",
            "name":"NAMEA"
        },
        {
            "type":"TYPEB",
            "name":"NAMEB"
        }
    ]
}
```

- - Response
```
{
    "result":"OK",
    "status":200
}
```

2. [PUBLISH] POST
- - Request 
```
{
    "device":[
        {
            "id":1,
            "value":"xxxx"
            "time":"YYYY-MM-DDThh:mm:ss.mmm"
        }
    ]
}
```

- - Response
```
{
    "result":"OK",
    "status":200
}
```

3.  [EXECUTE] PUT
- - Request e.g.
```
{
    "device":
    {
        "id":1,
        "result":"OK"
        "errcode":0,
        "option":{"value":0,"info":"xxxxxx"},
        "time":"YYYY-MM-DDThh:mm:ss.mmm"
    }
}
```

- - Response e.g.
```
{
    "result":"OK",
    "status":200
}
```

### Role
Adapter(Client) -> Access(Server)

### Protocal
1. [CONNACK] [PUT]
- - Request
```
{
    "name":"<ADAPER_NAME>",
    "service":"<SERVICE_NAME>",
    "service_key":"<KEY>",
    "device":[
        {
            "id":1
            "type":"<TYPEA>",
            "local_name":"<NAMEA1>",
            "alias_name":"<NAMEA2>",
            "last_value":"<111>"
        },
        {
            "id":2
            "type":"<TYPEB>",
            "local_name":"<NAMEB1>",
            "alias_name":"<NAMEB2>",
            "last_value":"<222>"
        }
    ]
}
```
- - Response
```
{
    "result":"OK",
    "status":200
}
```

2. [Event Push] POST
- - Request
```
{
    "device":
        {
            "id":1,
            "option":{"value":0,"info":"<xxxxxx>"},
            "noblock":false
        }
    ]
}
```
- - Response(BLOCK)
```
{
    "result":"OK",
    "status":200,
    "device":
    {
        "id":1,
        "result":"OK"
        "errcode":0,
        "option":{"value":0,"info":"<xxxxxx>"},
        "time":"<YYYY-MM-DDThh:mm:ss.mmm>"
    }
}
```
- - Response(NOBLOCK)
```
{
    "result":"OK",
    "status":200
}
```