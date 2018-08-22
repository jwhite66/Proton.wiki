Our strong preference is that titles work in Steam with no configuration or fiddling, and that remains our goal.  However, as we work towards that goal, there are sometimes shortcuts or workarounds that will get a game running before we can fix it properly.  These are some of those tips.

---
Leveraging Wine
---
The [Wine AppDB](https://appdb.winehq.org/) has a great deal of information about individual applications.  Sometimes there are tips and tricks for configuration applications there that can help you to get your game to run.

---
Running winecfg (or other winelib/windows programs)
---
In the launch version of Proton, when you run a game, Proton will create helper scripts in /tmp.  You can use these scripts to run Wine with the correct paths and WINEPREFIX variable.  So, for example:

```
/tmp/proton_run winecfg
```
will run winecfg.  You can also use that command to run other installers or other windows programs.

---
Running winetricks
---
To run winetricks, you would first need to make a copy of the /tmp/proton_run script, and then replace the last line (the call to wine) with a call to winetricks, and then winetricks should run using both the right WINEPREFIX and the Proton version of Wine.
