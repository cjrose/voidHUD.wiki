If you plan to stream public lobbies to Twitch/YouTube, it is highly advised you use the streamer mode of this HUD to ensure you are not stream sniped / have the server (or yourself) dosed.

To enable streamer mode, navigate to `voidHUD/_custom/_DISABLED` and move the `streamermode` folder to `_custom`. Restart your game if open for effects to take place. Then type `exec voidhud_streamermode_on` in console to enable settings to hide your identity in public games even more. Make sure to read the output of the script and try to avoid using the console at all times while streaming.

Once you are done streaming, move the `streamermode` folder back into `_DISABLED` and run `exec voidhud_streamermode_off` to return to normal settings in game.