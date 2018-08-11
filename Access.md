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

|Slave|IOType|Item|DataType|Format|
|:---|:---|:---|:---|:---|
|TestNum|OUT|value|INT|UINT32|
|TIME|OUT|value|DATE|ISO8601|
|CPUTEMP|OUT|value|DOUBLE|%0.2f|
|DHT11|OUT|temperature|INT|0 to 50 degrees Celsius with +-2 degrees accuracy|
|DHT11|OUT|humidity|INT|20 to 80% with 5% accuracy|
|BUZZER|IN|data|ARRAY||
|DIGITAL|IN|value|STRING|"X.X.X.X."|

- BUZZER e.g.
```
{
   "serial":[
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