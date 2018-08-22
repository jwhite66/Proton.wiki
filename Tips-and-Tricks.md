Our strong preference is that titles work in Steam with no configuration or fiddling.  However, as we work towards that goal, there are sometimes shortcuts or workarounds that will get a game running before we can fix it properly.  These are some of those tips.

---
Leveraging Wine
---
The [Wine AppDB](https://appdb.winehq.org/) has a great deal of information about individual applications.  Sometimes there are tips and tricks for configuring applications there that can help you to get your game to run.

---
Running winecfg (or other winelib/windows programs)
---
When you run a game, Proton can create helper scripts in /tmp.  You can use these scripts to run Wine with the correct paths and WINEPREFIX variable.  So, for example:

```
/tmp/proton_run winecfg
```
will run winecfg against the WINEPREFIX of the last game you ran.  You can also use that command to run other windows programs.

---
Running winetricks
---
To run winetricks, you can also use the the /tmp/proton_run script to get the path to Wine and the WINEPREFIX, but you need to replace the last line with your call to winetricks. The following set of commands would do this:
```
head --lines=-1 /tmp/proton_run > /tmp/wt
echo winetricks '"$@"' >> /tmp/wt
bash /tmp/wt
```
