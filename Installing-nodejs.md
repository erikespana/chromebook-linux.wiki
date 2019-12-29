Following the documentation didn't work.
1. https://nodejs.org/en/
2. Other Downloads (https://nodejs.org/en/download/)
3. Installing Node.js via package manager (https://nodejs.org/en/download/package-manager/)
4. Debian and Ubuntu based Linux distributions, Enterprise Linux/Fedora and Snap packages (https://github.com/nodesource/distributions/blob/master/README.md)

```
erikespana@penguin:~$ sudo curl -sL https://deb.nodesource.com/setup_12.x | bash -

## Installing the NodeSource Node.js 12.x repo...


## Populating apt-get cache...

+ apt-get update
Reading package lists... Done
W: chmod 0700 of directory /var/lib/apt/lists/partial failed - SetupAPTPartialDirectory (1: Operation not permitted)
E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
E: Unable to lock directory /var/lib/apt/lists/
W: Problem unlinking the file /var/cache/apt/pkgcache.bin - RemoveCaches (13: Permission denied)
W: Problem unlinking the file /var/cache/apt/srcpkgcache.bin - RemoveCaches (13: Permission denied)
Error executing command, exiting
```

Using Apt with "nodejs" worked.

```
erikespana@penguin:~$ sudo apt-get install nodejs
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following additional packages will be installed:
  libuv1
The following NEW packages will be installed:
  libuv1 nodejs
0 upgraded, 2 newly installed, 0 to remove and 0 not upgraded.
Need to get 3,248 kB of archives.
After this operation, 13.5 MB of additional disk space will be used.
Do you want to continue? [Y/n] y
Get:1 https://deb.debian.org/debian stretch/main arm64 libuv1 arm64 1.9.1-3 [73.8 kB]
Get:2 https://deb.debian.org/debian stretch/main arm64 nodejs arm64 4.8.2~dfsg-1 [3,174 kB]
Fetched 3,248 kB in 6s (491 kB/s)                                                  
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package libuv1:arm64.
(Reading database ... 48402 files and directories currently installed.)
Preparing to unpack .../libuv1_1.9.1-3_arm64.deb ...
Unpacking libuv1:arm64 (1.9.1-3) ...
Selecting previously unselected package nodejs.
Preparing to unpack .../nodejs_4.8.2~dfsg-1_arm64.deb ...
Unpacking nodejs (4.8.2~dfsg-1) ...
Setting up libuv1:arm64 (1.9.1-3) ...
Processing triggers for libc-bin (2.24-11+deb9u4) ...
Processing triggers for man-db (2.7.6.1-2) ...
Setting up nodejs (4.8.2~dfsg-1) ...
update-alternatives: using /usr/bin/nodejs to provide /usr/bin/js (js) in auto mode
```