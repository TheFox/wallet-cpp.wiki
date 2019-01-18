## macOS Dependencies

```bash
$ brew install boost yaml-cpp mstch gnuplot
```

## Debian 9 Dependencies

```bash
$ sudo apt-get install --no-install-recommends gnuplot5 libboost-filesystem-dev libboost-program-options-dev libboost-date-time-dev
```

## Dependencies for Building the Debian package

```bash
$ sudo apt-get install -y devscripts dh-make dh-exec
```

## Build from Source

You need a modern C++ compiler that supports C++17 and CMake 3.8 or later.

This will only build the binary.

```bash
$ ./bin/build.sh
```

Then the binary is available in `build_release/bin`.

If you want to install Wallet, run:

```bash
$ ./bin/install.sh
```

CMake can take a few options.

Variable             | Type   | Description
--------------------------------|--------|------------------------------------
CMAKE_INSTALL_PREFIX            | String | The install location.
PROJECT_SHARE_PREFIX            | String | The share/ folder location. Default: `<install_prefix>/share/wallet_cpp`
PROJECT_SHARE_RESOURCES_PREFIX  | String | The resources/ folder location. Default: `<share_prefix>/resources`

## Manually build from source

```bash
git clone https://github.com/TheFox/wallet-cpp.git wallet_cpp
cd wallet_cpp
mkdir build
cd build
cmake ..
make
sudo make install
```

## Build from source with gnuplot support

```bash
git clone https://github.com/TheFox/wallet-cpp.git wallet_cpp
cd wallet_cpp
mkdir build
cd build
cmake -DWALLETCPP_GNUPLOT_SUPPORT=ON ..
make
sudo make install
```

## Tested under

- macOS 10.13 High Sierra
- macOS 10.14 Mojave
- Debian GNU/Linux 9.5 (stretch)

## Built with

- GCC 6.3.0
- GCC 4.2.1 Compatible Clang 6.0.0
- GCC 4.2.1 Compatible Apple LLVM 10.0.0
