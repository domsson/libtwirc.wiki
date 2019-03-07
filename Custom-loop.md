# Introduction

`twirc_loop()` is a very convenient way to run an endless loop until the connection to the Twitch server is being terminated. However, when developing a somewhat sophisticated application, you might want more fine-grained control and do some other things in your main loop. This can easily be achieved as explained in the following section.

## `twirc_tick()`

`twirc_loop()` is actually very simple, it basically just calls `twirc_tick()` in a loop. Let's look at the latter:

```
int twirc_tick(twirc_state_t *s, int timeout);
```

As usual, the function takes the twirc state. In addition, it asks for a `timeout`. This controls for how long, in milliseconds, `twirc_tick()` will wait for IRC messages to come in until it gives control back to you. It will return 0 if everything went well, -1 if the connection to the server has been lost or a serious error has occurred, both of which are good reasons to end the loop and take some action.

If you wanted to grant `twirc_tick()` 1 second time in each iteration of your main loop, you could do the following:

```
while (twirc_tick(s, 1000) == 0)
{
    // Do all the things!
}
// Loop ended: we're either disconnected or ran into an error!
```

A simple example of how this allows you more control over your program is by introducing a flag that allows you to end the loop whenever you want. The flag could be flipped when the user wants to exit the program. You can then do this:

```
int running = 1;
while (twirc_tick(s, 1000) == 0 && running = 1)
{
    // Do all the things!
    // Some of these things might cause running to be set to 0.
}
// Loop ended: we're either disconnected or ran into an error 
// or the running flag has been set to 0.
```

And that's pretty much all there is to it.
