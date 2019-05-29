The [Twitch IRC docs](https://dev.twitch.tv/docs/irc/) are pretty comprehensive. However, some details are undocumented (at the time of writing). This page contains some of these undocumented details and features. It can be seen as a supplement to the official docs.

# Anonymous connection

While most tutorials and guides are based around a Twitch account with an OAuth token, you don't necessarily need those to connect to Twitch IRC: you can connect anonymously. This is great for simple programs, but you will only be able to read chat, not participate. Here is how an anonymous connection works (cheers to [BarryCarlyon from the Twitch Dev Forums](https://discuss.dev.twitch.tv/t/anonymous-connection-to-twitch-chat/20392)):

    PASS <random_string>
    NICK justinfan<random_number>

