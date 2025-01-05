## Updating your game

If you want to play online, first you need to install the latest official patch for UT2004: [Patch 3369](https://unrealarchive.org/unreal-tournament-2004/patches-updates/patches/patch-7-3369/index.html)




## Updating the Master Server addresses

1. Find your UT2004.ini file, which will be located in the **"System"** folder of your game install.

    Some default install locations:
    * The original installer will install to _**C:\UT2004**_
    * GOG will install to _**C:\GOG Games\Unreal Tournament 2004**_
    * Steam will install to _**C:\Program Files (x86)\Steam\steamapps\common\Unreal Tournament 2004**_ (You can also right click the game name in your library, go to the "Manage" menu, and click "Browse local files" to go directly to the install directory)

2. Open the UT2004.ini file in your text editor of choice and find the section with the header **[IpDrv.MasterServerLink]**
3. Delete the lines that start with "MasterServerList=" and replace them with the following:
```
MasterServerList=(Address="utmaster.openspy.net",Port=28902)
MasterServerList=(Address="ut2004master.333networks.com",Port=28902)
MasterServerList=(Address="ut2004master.errorist.eu",Port=28902)
```
4. Enjoy playing online!