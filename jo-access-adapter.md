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
    "type":"CONNECT",
    "name":"Access001",
    "callback_url":"http://127.0.0.1:5000/callback", 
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
    "type":"CONNECT",
    "result":"OK",
    "status":200
}
```

2. [PUBLISH] POST
- - Request 
```
{
    "type":"PUBLISH",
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
    "type":"PUBLISH",
    "result":"OK",
    "status":200
}
```

3.  [EXECUTE] PUT
- - Request e.g.
```
{
    "type":"EXECUTE",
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
    "type":"EXECUTE",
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
    "type":"CONNACK",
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
    "type":"CONNACK",
    "result":"OK",
    "status":200
}
```

2. [EVTPUSH] POST
- - Request
```
{
    "type":"EVTPUSH",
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
    "type":"EVTPUSH",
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