setupauth()

#### NAME
twlibc_setupauth - logs in to the twitch IRC servers

#### SYNOPSIS
```c
#include "twitchlib.h"
twlibc_setupauth(twitch_connection* twconn,
                 const char* oauth,
                 const char* nick, 
                 const char* output, 
                 int length);
```
#### DESCRIPTION
twlibc_setupauth logs you in as a client to the twitch IRC. 

twlibc_setupauth expects `twconn` to be the struct that is returned from twlibc_init() function.

`oauth` is the oauth key that you can get [here](https://twitchapps.com/tmi/). 
*Note: 'oauth:' is part of the oauth key*

`nick` is the nickname of your bot, this is a requirement from twitch however it does not affect the name of your twitch bot. It will assume the name of the account linked to the oauth key.

output is the buffer where the response from the IRC chat will be stored into. It will copy a maximum of `length` into the buffer.

You can pass the value `NULL` to `output` if you don't need the return string. 

#### RETURN VALUE
On success, the integer 0 is returned. 

On error, -1 is returned and errno is set appropriately.

