# OpenPGP guide

To load an OpenPGP applet on a ring we first need to compile it. This guide is based on Ubuntu Linux but with minor modifications should be possible to use on Windows as well.

The are couple of different open source OpenPGP applets that we tested and the one we found to be compatible with the ring is the Yubikey Neo OpenPGP implementation. The original code repository can be found here: https://github.com/Yubico/ykneo-openpgp



## Disclaimer

NFC Ring / McLear Ltd can not be held liable for lost rings, malfunctioning applet or any damages caused by aforementioned events. We strongly recommend backing up any data (eg: keys) that is stored on a ring to mitigate any terrible situations.



## **Prerequisites:**

* Ubuntu 18.04 or similar
* Java compiler
* Ant
* NFC reader (such as ACR122U from ACS)
* GPro (download it from www.github.com/MartinPaljak/GlobalPlatformPro)
* Kleopatra or alternative software that offers OpenPGP card support



## Compiling applet

1. Clone Yubikey OpenPGP repository:

   ```git clone git@github.com:Yubico/ykneo-openpgp.git```

2. Change directory to inside the cloned repository:

   ```cd ykneo-openpgp```

3. If you don't have a Javacard 2.2.2. SDK installed, you can get it conveniently by adding a git submodule with all the Javacard SDK versions:

   ```git submodule add https://github.com/martinpaljak/oracle_javacard_sdks sdks```

4. Run ant:

   ```ant -DJAVACARD_HOME=./sdks/jc222_kit/```

   **Note:** if you already have JavaCard 2.2.2 SDK installed somewhere else, you can specify it by changing the path in the command above.

5. If the ```ant``` succeeded in building a cap file, the generated cap file will be in ```applet/bin/openpgpcard/javacard/openpgpcard.cap```.



## Loading applet on the ring

First, we need to remove factory installed applet if it exists on the ring.

1. List all the applications:

   ```java -jar gp.jar --list```.

2. If there is a PKG **D276000085** entry then use the following command to remove it:

   ```java -jar gp.jar --delete D276000085```

3. Install the compiled applet using following command:

   ```java -jar gp.jar --install ./applet/bin/openpgpcard/javacard/openpgpcard.cap --default```

   Loading the applet should take around 5 seconds.



## Testing the applet

For testing the OpenPGP applet on a ring,  Kleopatra GUI can be used. Smartcard related section can be found in Tools menu > Manage smartcards.

**Note:** Kleopatra requires refreshing in case you opened the GUI before the ring was on a reader. To refresh, press F5 or View > Redisplay.

You're now ready to start configuring the applet with your information and keys. To get you started, the default PIN is '123456' and admin PIN is '12345678'. For more information refer to https://github.com/Yubico/ykneo-openpgp and https://developers.yubico.com/PGP/

**Note:** We highly recommend backing up your keys you've generated on the ring to prevent data loss in case the ring gets lost or damaged.
