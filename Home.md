Twitch libc is a library to communicate with the Twitch IRC chat written in C. It was written to stop programmers having to waste their time with communicating with IRC and sockets and so on so the programmer can just get on with what they want to create. 

The functions in Twitch libc are written similarly in style to already existing libc functions so it should not be too hard to get used to.

---
#### A quick word on the Twitch IRC and this library

A detailed version of the twitch IRC documentation can be found [here](https://dev.twitch.tv/docs/irc) but it works just like most IRCs. Here are some ground rules to avoid any confusion when using this library.  You can skip this if you have experience with IRCs;

- To be able to read from a twitch channel you first need to join in, however to send a message to a twitch channel you do not necessarily have to be joined in the channel
-  The twitch IRC will send a `ping` to your connected client once about every 5 minutes, as this library does not interact with the messages sent from the twitch servers, the library **will not** respond to those pings.
- This library supports SSL via the C openSSL library. Although the way ive written this *might* change in the near future. There won't be any security updates though so itll just be a programmer ux update. 
