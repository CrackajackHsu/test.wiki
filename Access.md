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
{"SLAVE":"TestSensor", "data":{}}
{"SLAVE":"TestModule", "data":{}}
```

- Response
```
{“SLAVE”:“TestSensor”, "data":{}}
{"SLAVE":"TestModule", "data":{}}
```

### INPUT Module
|Slave|Item|DataType|Format|
|:---|:---|:---|:---|
|TIME|value|DATE|ISO8601|
|CPUTEMP|value|DOUBLE|%0.2f|
|DHT11|temperature|INT|0 to 50 degrees Celsius with +-2 degrees accuracy|
|DHT11|humidity|INT|20 to 80% with 5% accuracy|

### OUTPUT Module
|Slave|Item|DataType|Sync|
|:---|:---|:---|:---|
|TEST|value|STRING|-|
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