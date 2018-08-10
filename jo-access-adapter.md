### Data Stream
```
                 +------------------------------+                     +----------------------------+
                  |                              |                     |                            |
                  |             PaaS  A          |                     |       PaaS  B              |
                  |                              |                     |                            |
                  |                              |                     |                            |
                  |                              |                     |                            |
                  +-------+-----+----------------+                     +-----+-----+----------------+
                          ^     |                                            ^     |
                          |     |                                            |     |
                          |     |                                            |     |
                          | WAN |                                            | WAN |
                          |     |                                            |     |
                          |     |                                            |     |
                  +-------+-----v----+                                 +-----+-----v-----+
                  |                  |                                 |                 |
                  |                  |                                 |                 |
                  |   Adapter A      |                                 |  Adapter B      |
                  |                  |                                 |                 |
                  |                  |                                 |                 |
                  +---+---+----------+                                 +------+--^-------+
                      |   ^                                                   |  |
                      |   |                                                   |  |
                      |   |                                                   |  |
                  +---v---+---------------------------------------------------v--+-----------------------+
                  |                               LAN                                                    |
                  +-----------^---+----------------------------^--+--------------------------^--+--------+
                              |   |                            |  |                          |  |
                              |   |                            |  |                          |  |
                              |   |                            |  |                          |  |
+----------+      +-----------+---v--------+       +-----------+--v---------+     +----------+--v--------+
| module   |      |                        |       |                        |     |                      |
|          +------>                        |       |                        |     |                      |
+----------+      |                        |       |                        |     |                      |
                  |   Access(Blocker)-1    |       |   Access(Blocker)-2    |     |   Access(Blocker)-3  |
+----------+      |                        |       |                        |     |                      |
|          +------>                        |       |                        |     |                      |
| module   |      |                        |       |                        |     |                      |
+----------+      |                        |       |                        |     |                      |
                  |                        |       |                        |     |                      |
                  +---+---------------+----+       +-------+--^-------------+     +----------------------+
                      |               |                    |  |
                      |               |                    |  |
                      |               |                    |  |
                      |               |                    |  |
                  +---v------+   +----v-----+          +---v--+--------+
                  |          |   | sensor   |          |               |
                  | sensor   |   |          |          | controller    |
                  +----------+   +----------+          |               |
                                                       |               |
                                                       +---+---------^-+
                                                           |         |
                                                           |         |
                                                       +---v----+  +-+-------+
                                                       | sensor |  | module  |
                                                       +--------+  +---------+

```
### Role
ACCESS -> ADAPTER

### Protocol (HTTP 1.1)
1. [Connect] GET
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

2. [Data submit] POST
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

3.  [Execute result] POST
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
ADAPTER -> ACCESS(MODE:EVENT)

### Protocal
1. [Connected] [PUT]
- - Request
```
{
    "name":"ADAPER_NAME",
    "service":"SERVICE_NAME",
    "service_key":"KEY",
    "device":[
        {
            "id":1
            "type":"TYPEA",
            "local_name":"NAMEA1",
            "alias_name":"NAMEA2",
            "last_value":"111"
        },
        {
            "id":2
            "type":"TYPEB",
            "local_name":"NAMEB1",
            "alias_name":"NAMEB2",
            "last_value":"222"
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
            "option":{"value":0,"info":"xxxxxx"},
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
        "option":{"value":0,"info":"xxxxxx"},
        "time":"YYYY-MM-DDThh:mm:ss.mmm"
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