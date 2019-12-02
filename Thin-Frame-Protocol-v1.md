# Mensa Thin Frame Protocol

## Frame

### Frame Header

```c
struct frame_head{
 uint16_t datalen;// LE
 uint8_t type;
 uint8_t exvalue;
};
```
Why Little Endian, because almost all popular operating system platforms basically adopt Little Endian.


### Startup Frame
Startup Frame like Data Frame, type and exvalue is zero.

```txt
+--------------+---------+-----+
| Frame Header | Argv    | Env |
+--------------+---------+-----+

http://bsonspec.org/spec.html

//frame-header ArgvLen Argv EnvLen Env
```
ArgvLen and EnvLen uint16 (Network Byte Order)

Argv details (ArgvLen include all NUL):

```
arg0 NUL arg1 NUL ... argN NUL
```

Env details  (EnvLen include all NUL)::

```
env0=A NUL env1=b NUL ... envN=X NUL
```

Startup Frame result:

```c
struct startup_frame_result{
 uint32_t status; //
 char kmessage[124]; // short message
};
```

### Control Frame

Control Frame datalen is zero and type not zero.

|Frame|Magic Number|Details|
|---|---|---|
|PING|1|Keep Alive exvalue ignore|
|Close I/O|2|stdin-0,stdout-1,stderr-2|
|Exit code|3|0~255|
|Control Result|4|OK: 0,ERROR table 1~255|

### Data Frame

Read `Data Frame` flush buffer[datalen].
