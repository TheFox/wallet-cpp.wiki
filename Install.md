## Dependencies

- [CMake](https://cmake.org/) (For building)
- [Boost](https://www.boost.org/) (Filesystem / DateTime / Program Options)
- [yaml-cpp](https://github.com/jbeder/yaml-cpp) (Data source)
- [mstch](https://github.com/no1msd/mstch) (Mustache for C++: generate HTML files)

### Recommended

- [gnuplot](http://www.gnuplot.info/)

### Optional

- [termcolor](https://github.com/ikalnytskyi/termcolor) (Color in Terminal)
- [Catch2](https://github.com/catchorg/Catch2) (Unit tests)

## Install on macOS via Homebrew

1. Add the [`thefox/brewery`](https://github.com/TheFox/homebrew-brewery) tap to brew.
	
	```bash
	$ brew tap thefox/brewery
	```

2. Actual installation.
	
	```bash
	$ brew install wallet-cpp
	```

3. Test successful installation.
	
	```bash
	$ wallet-cpp --help
	```

## Install via Debian repository

Only Debian 9 (stretch) is supported.

Add the public GPG key to the apt sources keyring:

```bash
wget -qO - https://fox21.at/christian_mayer.asc | sudo apt-key add -
```

Verify key on the keyring. This should print out informations about the key:

```bash
apt-key list 2814B4288C4594FF0BA75571F96ED997C9382D47
```

Add apt source file and update:

```bash
echo 'deb https://debian.fox21.at/ stretch main' > /etc/apt/sources.list.d/fox21at.list
apt-get update
```

Install the package:

```bash
sudo apt-get install wallet-cpp
```

Now you can run the program:

```bash
wallet --help
```

## Install under Debian via .deb file

Go to the [GitHub releases page](https://github.com/TheFox/wallet-cpp/releases) and download the desired version file. Then run:

```bash
sudo dpkg --install <deb_file>
```
