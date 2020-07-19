#### NAME
twitch_connection - a struct that contains connection information to the twitch irc servers.

#### SYNOPSIS
```c
#include "twitchlib.h"
typedef struct{
  SSL_CTX* ctx;
  SSL* ssl;
  int socket;
  int usingSSL;
} twitch_connection;
```
#### DESCRIPTION
`ctx` contains the SSL_CTX instance

`ssl` contains the SSL instance

`socket` contains the File Descriptor for the socket

`usingSSL` either 1 or 0, showing if the struct was initialized using SSL


