#### NAME
twlibc_parseSender - parses the username of a sender of the given message

#### SYNOPSIS
```c
#include "twitchlib.h"
char* twlibc_parseSender(char* message);
```
#### DESCRIPTION
returns a pointer to the name of the sender of a message, allocated by `malloc`

the return of this function is allocated by `malloc` and so can be free'd. 

#### RETURN VALUE
On success, the pointer to the string is returned. 

On error, NULL is returned and errno is set appropriately.

