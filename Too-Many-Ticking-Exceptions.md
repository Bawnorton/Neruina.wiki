## Too Many Ticking Exceptions

Since 2.0.0 Neruina has a threshold of Ticking Exceptions that can occur in a short period, once reached a crash report is generated and Neruina forces the game to close.

The default threshold is 10 and the oldest entry is removed every 200 ticks (10 seconds). The threshold can be changed in the config by changing the value of `ticking_exception_threshold`. If it's set to -1, the threshold will be ignored and Neruina will not deliberately crash the game.

### What to do next?

- If you are playing a modpack, share the crash report with the modpack author.
- If you are playing with your own mods, identify if any of the reported ticking exceptions were caused by one of those mods and report that to the mod author
- If you can't read the crash report, head over to the [NeoForge](https://discord.gg/UvedJ9m) or [Fabric](https://discord.com/invite/v6v4pMv) discord servers and ask for help in the user sections, someone there will be able to identify the cause.