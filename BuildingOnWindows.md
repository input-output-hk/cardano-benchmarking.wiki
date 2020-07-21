# Building _cardano-benchmarking_ on Windows

## Pre-requisites
Please, download and install the following packages:

* [git](https://git-scm.com/download/win)
* [stack](https://docs.haskellstack.org/en/stable/install_and_upgrade/)
* [mingw](http://mingw.org/wiki/Getting_Started)

Open a MSYS MINGW64 terminal ![MINGW64](mingw64.png) and verify that the programs are available:

```
git --version
stack --version
```

## Preparation

1) checkout code
```
git clone https://github.com/input-output-hk/cardano-benchmarking.git
```

2) edit `stack.yaml` file
and comment out, i.e. removing the '#', lines that reference the package "http-client". This is found towards the end of the file.

3) download [libsodium](https://download.libsodium.org/libsodium/releases/) (*-mingw.tar.gz)
and install in `/usr/local`:
```
cd /usr/local
tar xzf /c/Users/${USER}/Downloads/libsodium-*mingw.tar.gz
```

4) point $PKG_CONFIG_PATH to the extracted libsodium
```
export $PKG_CONFIG_PATH=/usr/local/libsodium-win64/lib/pkgconfig:$PKG_CONFIG_PATH
```

5) edit pkg-config definition in `/usr/local/libsodium-win64/lib/pkgconfig/libsodium.pc`
change the first two lines accordingly:
```
prefix=C:\\MinGW\\msys64\\usr\\local
exec_prefix=${prefix}
```
(the correct location of MinGW on your system may be different)

6) edit library location in `/usr/local/libsodium-win64/lib/libsodium.la`
change the following lines to contain an absolute path to the DLL:
```
dlname='/usr/local/libsodium-win64/lib/libsodium-23.dll'
```
and the "lib" directory:
```
libdir='/c/mingw/msys64/usr/local/lib'
```

7) build the project and all dependencies using `stack`

```
stack build --extra-include-dirs=/usr/local/libsodium-win64/include --extra-lib-dirs=/usr/local/libsodium-win64/lib
```
