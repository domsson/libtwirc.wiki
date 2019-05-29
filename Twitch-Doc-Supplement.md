The [Twitch IRC docs](https://dev.twitch.tv/docs/irc/) are pretty comprehensive. However, some details are undocumented (at the time of writing). This page contains some of these undocumented details and features. It can be seen as a supplement to the official docs.

# Message length limit

An IRC message usually contains several parts: tags, prefix, command and parameters. According to the IRC spec, the whole thing has a [limit of 512 bytes](https://tools.ietf.org/html/rfc2812#section-2.3). However, according to my tests, Twitch IRC seems to use this limit for only the actual chat message part of the IRC message. This means two things:

- An IRC message from/to Twitch may very well exceed 512 bytes
- The actual chat message is limited to 510 bytes (512 minus 2 for `\r\n`)

Interestingly enough, the Twitch.tv website does not currently implement any client-side message length checks. This means you can type in and send chat messages that exceed the 510 character limit and the message will be displayed in full on your side - but will be truncated to 510 characters for everyone else.

# User name and display name length limits

According to a [reddit post from 2015](https://www.reddit.com/r/Twitch/comments/32w5b2/username_requirements/) and [BarryCarlyon](https://discuss.dev.twitch.tv/t/max-length-for-user-names-and-display-names/21315), both the user names (nicks) and display names on Twitch can not exceed 25 characters.

# Anonymous connection

While most tutorials and guides are based around a Twitch account with an OAuth token, you don't necessarily need those to connect to Twitch IRC: you can connect anonymously. This is great for simple programs, but you will only be able to read chat, not participate. Here is how an anonymous connection works (cheers to [BarryCarlyon from the Twitch Dev Forums](https://discuss.dev.twitch.tv/t/anonymous-connection-to-twitch-chat/20392)):

    PASS <random_string>
    NICK justinfan<random_number>

# IPv6 support

According to my tests and the [statement of Twitch Dev Forum user george](https://www.reddit.com/r/Twitch/comments/32w5b2/username_requirements/), Twitch IRC does _not_ currently support connections via IPv6.
