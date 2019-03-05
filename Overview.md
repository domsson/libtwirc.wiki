# Twitch IRC chat

Twitch chat is based upon the IRC protocol, but doesn't implement all of it's features. In turn, Twitch added some commands that are not present on regular IRC servers. If you have some experience with IRC, interacting with Twitch IRC and using `libtwirc` should be pretty easy. If you have no experience, you should still get the hang of it rather quickly, as IRC is a straight-forward protocol.

## IRC messages

Communication with the Twitch IRC chat servers works by sending certain plain-text messages back and forth in an asynchronous manner. The server will reply to some messages that you send, but not all. Some messages from the server result from the actions of other users, some are information directly form the server. Here are two examples for messages you might receive from the server:

```
PING :tmi.twitch.tv
:domsson!domsson@domsson.tmi.twitch.tv PRIVMSG #domsson :Hey guys, what's up?
```

## Event handling

`libtwirc` will connect to the Twitch chat for you and allow you to send messages to and receive messages from the chat server. Incoming messages will be pre-processed into pieces that are easy to parse. You will have to write event handler functions that take care of the incoming communication. 

See section [events](Events).

## IRC commands

To carry out actions in chat, like joining channels (streams), sending messages to the chat or sending whispers to users, you can use the many provided command functions in `libtwirc`. 

See section [commands](Commands).

