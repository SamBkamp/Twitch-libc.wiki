twlibc_leavechannel

#### NAME
twlibc_leavechannel - leaves a channel

#### SYNOPSIS
```c
#include "twitchlib.h"
int twlibc_leavechannel(int sockfd, const char* channel, char output, int length);
```
#### DESCRIPTION
twlibc_leavechannel leaves a channel referenced by `channel`. 

twlibc_leavechannel() expects `sockfd` to be the file descriptor of the socket used to 
connect to the twitch irc. 

output is the buffer where the response from the IRC chat will be stored into. It will copy a maximum of `length` into the buffer.

You can pass the value `NULL` to `output` if you don't need the return string. 

**Note:** `channel` is expected to be prepended with the '#'; eg. `#shroud` if you want to join Shrouds twitch chat. 

#### RETURN VALUE
On success, the integer 0 is returned. 

On error, -1 is returned and errno is set appropriately.

