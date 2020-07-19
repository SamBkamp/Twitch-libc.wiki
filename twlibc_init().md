#### NAME
twlibc_init - initializes the socket with the twitch irc.

#### SYNOPSIS
```c
#include "twitchlib.h"
twitch_connection* twlibc_init(int usingSSL);
```
#### DESCRIPTION
the `twlibc_init()` function returns a struct of type `twitch_connection` that contains all the connection information that is used by the library to interface with the twitch irc servers. 

twlibc_init() expects to be passed one integer, 0 or 1 for the non-SSL and SSL connections respectively. 

#### RETURN VALUE
On success, a struct of type `twitch_connection` is returned .

On error, -1 is returned and errno is set appropriately.

