# `twirc_events_t *evt`

The event struct will be handed into your event handler functions for almost all events. Only for the `connect` and `disconnect` events will this be `NULL`. When given, it contains all the information about the received message. It provides the raw message, the individual parts of the message, as well as some convenience members that give direct access to often required pieces of information. The event struct contains the following members:

- **`char *raw`**  
Contains the raw IRC message as received from the server. Great for debugging.

- **`char *prefix`**  
The prefix part of the IRC message as defined in the IRC RFC. This is usually either `tmi.twitch.tv` or a string like `domsson!domsson@domsson.tmi.twitch.tv`, where `domsson` is the username of the user who caused the event. If the 
message did not contain a prefix, this will be `NULL`.

- **`char *command`**  
The command part of the IRC message as defined in the IRC RFC. This is mostly `PRIVMSG` or `NOTICE`, but can be a lot of other things, some of them specific to Twitch IRC.

- **`char **params`**  
Array of strings, where each string is a parameter of the IRC message as defined in the IRC RFC. The parameters usually contain the channel and actual chat message, but it always depends on the type of event. If the message did not contain any parameter, this will be `NULL`.

- **`size_t num_params`**  
Number of parameters in `params`.

- **`int trailing`**  
The index of the trailing (last) parameter in `params`.

- **`twirc_tag_t **tags`**  
An array of `twirc_tag_t` structs, where every struct contains the members `key` and `value`. Each struct contains one tag from the IRC message as described in the IRCv3 spec. Will be `NULL` if the message did not contain any tags.

- **`size_t num_tags`**  
Number of elements in `tags`.

- **`char *origin`**  
If the `prefix` represented a username, this is the cleaned version of it that can be used as argument for other functions. If the `prefix` did not contain a username, this will be `NULL`.

- **`char *channel`**  
If the parameters contained a channel, it will be provided in `channel`, otherwise this will be `NULL`.                     

- **`char *target`**  
If a message had a target user, for example the target of a ban, timeout, host or raid, it will be provided in `target`. Otherwise, this will be `NULL`.

- **`char *message`**  
If the IRC message contained an actual text message, which is always the case for regular chat messages in a channel, it can be accessed through this member. Otherwise this will be `NULL`.

- **`char *ctcp`** 
In case of a CTCP message, which is a special type of IRC message, this will contain the CTCP command. Otherwise `NULL`.

# Callbacks

### `twirc_callback connect`

Will be fired once the connection to the server has been established. This is the only event for which the `twirc_event_t *` will actually be `NULL`. You most likely don't need to handle this, it makes more sense to handle the `welcome` and/or `globaluserstate` events.

### `twirc_callback welcome`

We received the welcome message (command "001") from the server, which means we are now logged in.

### `twirc_callback globaluserstate`

Similar to `welcome`, as it also indicated successful login, but this carries additional information in the tags, for example your Twitch user ID.

### `twirc_callback capack`

Twitch confirmed capabilities that we have requested. The request is being done automatically by `libtwirc` and it is highly unlikely that Twitch would not grant them, so you can probably ignore this.

### `twirc_callback ping`

The Twitch server will send you a PING every now and then. You have to react to this with an appropriate PONG, otherwise you will be disconnected. Fortunately for you, `libtwirc` does this automatically for you, so you don't need to handle this event unless you want to know about pings for some other reason.

### `twirc_callback join`

A user has joined a channel we're in. Notice, however, that these events will be sent in batches and you will usually receive one for every user in a channel that you have just joined. This is not a reliable way to detect users actually coming into a stream. You should probably only use this to detect your own joining of channels.

### `twirc_callback part`

A user has left a channel we're in. Equally unreliable as `join`, I don't recommend doing anything with this.

### `twirc_callback mode`

User in a channel we're in gained/lost mod status. Also comes in batches. Sometimes isn't send at all. Not very reliable, hence not too helpful.

### `twirc_callback names`

When you join a channel, you will receive a list of users in the channel - unless there are too many users in the channel, in which case you will only receive a list of the moderators in the channel. This is the event that catches this list. Note, however, that the list can come in multiple separate messages.

### `twirc_callback privmsg`

A user in a channel we're in has sent a message to the channel. In other words, a chat message. You probably want to handle this.

### `twirc_callback whisper`

We have received a whisper (private message).

### `twirc_callback action`

A user used the `/me` command in a channel we're in.

### `twirc_callback notice`

Notices from the server. There is a whole host of possible notices. I recommend handling these and logging/printing them to get a good idea of what comes through here.

### `twirc_callback roomstate`

Channel setting changed OR join

### `twirc_callback usernotice`

Sub, resub, giftsub, raid, ritual

### `twirc_callback userstate`

User joins or chats in channel (?)

### `twirc_callback clearchat`

Chat history purged or user banned

### `twirc_callback clearmsg`

A chat message has been removed

### `twirc_callback hosttarget`

Channel starts or stops host mode

### `twirc_callback reconnect`

Server is going for a restart soon

### `twirc_callback disconnect`

Connection interrupted. The event struct will be NULL for this event!

### `twirc_callback invalidcmd`

Server doesn't recognize a command you've sent earlier.

### `twirc_callback other`

Everything else.

### `twirc_callback outbound`

Messages we send TO the server