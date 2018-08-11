```
+-----------------------------------------+
|                         +---------------+                  +---------------+
|                         |               +------------------+               |
|                         |handler        |Serial            | controller    |
|        Access           |               +------------------+               |
|                         +---------------+                  |               |
|                                         |                  +-+-----------+-+
+-----------+ +----------+ +--------------+                    |           |
|           | |          | |              |                    |           |
|handler    | |handler   | |handler       +---+                |           |
|           | |          | |              |   |          +-----+--+  +-----+---+
+--+--------+-+----+-----+-+---+----------+   |          | sensor |  | module  |
   |               |           |              |          +--------+  +---------+
   |               |           |              |
   |               |           |              |
   |               |           |              |
+--+-------+  +----+-----+  +--+-------+  +---+------+
|module    |  |sensor    |  |module    |  |sensor    |
|          |  |          |  |          |  |          |
+----------+  +----------+  +----------+  +----------+
```

- BroadCast
```
{"SLAVE":null}
or
{"SLAVE":""}
```

- To Slave Handler
```
{"SLAVE":"TestSensor"}
{"SLAVE":"TestModule"}
```

- Response
```
{“FROM”:“TestSensor”, "data":{"item":"<value>"}}
{"FROM":"TestModule", "data":{"item":"<value>"}}
```

### INPUT Module
|Slave|Item|DataType|Format|
|:---|:---|:---|:---|
|TestNum|value|INT|UINT32|
|TIME|value|DATE|ISO8601|
|CPUTEMP|value|DOUBLE|%0.2f|
|DHT11|temperature|INT|0 to 50 degrees Celsius with +-2 degrees accuracy|
|DHT11|humidity|INT|20 to 80% with 5% accuracy|

### OUTPUT Module
|Slave|Item|DataType|Sync|
|:---|:---|:---|:---|:---|
|BUZZER|data|OBJECT|async|
|DIGITAL|value|STRING|sync|

- BUZZER e.g.
```
{
   "data":[
      {
         "pos":0,
         "delay":10,
         "ferq":0
      },
      {
         "pos":1,
         "delay":100,
         "ferq":440
      }
   ]
}
```

- DIGITAL e.g.
```
{data:"8.8.8.8."}
```