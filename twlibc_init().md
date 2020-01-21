#### NAME
twlibc_init - initializes the socket with the twitch irc.

#### SYNOPSIS
```c
#include "twitchlib.h"
int twlibc_init();
```
#### DESCRIPTION
initializes a socket with twitch servers and returns a file descriptor that is write() and read()'able.  

initializing several sockets has not been tested yet but I assume it leads to undefined behavior.

#### RETURN VALUE
On success, a file descriptor is returned. 

On error, -1 is returned and errno is set appropriately.

