This is `pip list --user` after I accidentally installed cloud-volume outside of a virtualenv (it wasn't really my fault – my prompt told me I was in a virtualenv but somehow pip installed outside of it), and then I went into `~/.local/` and hid all the files that had that accidental install as a timestamp to effectively uninstall everything that I had just installed.

```
Package           Version
----------------- -------
distlib           0.3.7
filelock          3.12.4
pbr               5.11.1
pip               23.3
platformdirs      3.10.0
stevedore         5.1.0
virtualenv        20.24.5
virtualenv-clone  0.5.7
virtualenvwrapper 4.8.4
wheel             0.41.2
```

This looks good – there are a few here that I'm not 100% positive were installed by virtualenvwrapper, but it's believable that they all were. And I don't want anything installed outside of a virtualenv other than virtualenvwrapper and its dependencies.

And this is the full `pip list`. Since I haven't installed anything systemwide (I make it a habit to never `sudo pip install` anything), these all should be packages that were installed with the OS. Glancing through the package names, I would say this is believable enough.

```
Package                 Version
----------------------- ----------------
apturl                  0.5.2
attrs                   21.2.0
bcrypt                  3.2.0
blinker                 1.4
Brlapi                  0.8.3
certifi                 2020.6.20
chardet                 4.0.0
click                   8.0.3
colorama                0.4.4
command-not-found       0.3
cryptography            3.4.8
cupshelpers             1.0
dbus-python             1.2.18
defer                   1.0.6
distlib                 0.3.7
distro                  1.7.0
distro-info             1.1+ubuntu0.1
duplicity               0.8.21
fail2ban                0.11.2
fasteners               0.14.1
filelock                3.12.4
future                  0.18.2
greenlet                1.1.2
httplib2                0.20.2
idna                    3.3
importlib-metadata      4.6.4
jeepney                 0.7.1
jsonschema              3.2.0
keyring                 23.5.0
language-selector       0.1
launchpadlib            1.10.16
lazr.restfulclient      0.14.4
lazr.uri                1.0.6
lockfile                0.12.2
louis                   3.20.0
macaroonbakery          1.3.1
Mako                    1.1.3
MarkupSafe              2.0.1
monotonic               1.6
more-itertools          8.10.0
msgpack                 1.0.3
netifaces               0.11.0
nftables                0.1
oauthlib                3.2.0
olefile                 0.46
paramiko                2.9.3
pbr                     5.11.1
pexpect                 4.8.0
Pillow                  9.0.1
pip                     23.3
platformdirs            3.10.0
protobuf                3.12.4
ptyprocess              0.7.0
pycairo                 1.20.1
pycups                  2.0.1
PyGObject               3.42.1
pyinotify               0.9.6
PyJWT                   2.3.0
pymacaroons             0.13.0
PyNaCl                  1.5.0
pynvim                  0.4.2
pyparsing               2.4.7
pyRFC3339               1.1
pyrsistent              0.18.1
python-apt              2.4.0+ubuntu2
python-dateutil         2.8.1
python-debian           0.1.43+ubuntu1.1
pytz                    2022.1
pyxdg                   0.27
PyYAML                  5.4.1
reportlab               3.6.8
requests                2.25.1
screen-resolution-extra 0.0.0
SecretStorage           3.3.1
setuptools              59.6.0
six                     1.16.0
ssh-import-id           5.11
stevedore               5.1.0
systemd-python          234
ubuntu-advantage-tools  8001
ubuntu-drivers-common   0.0.0
ufw                     0.36.1
unattended-upgrades     0.1
urllib3                 1.26.5
usb-creator             0.3.7
virtualenv              20.24.5
virtualenv-clone        0.5.7
virtualenvwrapper       4.8.4
wadllib                 1.3.6
wheel                   0.41.2
xdg                     5
xkit                    0.0.0
zipp                    1.0.0
```