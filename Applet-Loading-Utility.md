## Applet loading utility

To load an applet on a ring we will use a GlobalPlatformPro (written by Martian Paljak) utility. This is open source software and freely available on GitHub. GPPro can be used to load and delete applets, change keys, change CPLC, lock cards and many more. More details about GlobalPlatformPro can be found at <https://github.com/martinpaljak/GlobalPlatformPro/>



To download the utility, go to https://github.com/martinpaljak/GlobalPlatformPro/releases/latest. Based on  your operating system download one of the files:

* Ubuntu - gp.jar
* Windows - gp.exe

Move downloaded file to your project root directory.



On Ubuntu OS, the utility can be executed the following way (in Terminal):

```bash
$ java -jar gp.jar --list
```

On Windows (PowerShell):

```powershell
> ./gp.exe --list
```

**Note: For consistency throughout the tutorial, all GlobalPlatformPro commands will be written in Linux style. For running the commands on Windows please replace 'java -jar gp.jar' with './gp.exe'. **


---

## Done

This concludes the quick start tutorial on how to set up basic toolchain, build an applet from source and how to load it on a ring.
