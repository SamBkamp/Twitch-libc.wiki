twlibc_msgchannel()

#### NAME
twlibc_msgchannel - send a message to a twitch channel

#### SYNOPSIS
```c
#include "twitchlib.h"
int twlibc_msgchannel(int sockfd, const char* channel, const char* message);
```
#### DESCRIPTION
twlibc_msgchannel() sends `message` to the channel referred to by the channel identifier `channel`. 

twlibc_msgchannel() expects `sockfd` to be the file descriptor of the socket used to connect to the twitch irc. 

**Note:** `channel` is expected to be prepended with the '#'; eg. `#shroud` if you want to connect to Shrouds twitch chat. 

**Note 2:** if you are using SSL, you can pass NULL to the sockfd because its not used.

#### RETURN VALUE
On success, the integer 0 is returned. 

On error, -1 is returned and errno is set appropriately.

