Welcome to the homebridge-tidbyt wiki!

# Articles

### [Creating an XBOX Live Gamerscore Custom App](https://github.com/drudge/homebridge-tidbyt/wiki/Creating-an-XBOX-Live-Gamerscore-Custom-App)

***

# [Custom App Registry](https://github.com/drudge/homebridge-tidbyt/wiki/Custom-App-Registry)

***

# FAQ

### How are you running this plugin?

I’m running Homebridge on a Raspberry Pi 4 using the official image based on Raspbian.

### How do you install Pixlet on the Raspberry Pi?

I installed Pixlet using the method outlined here, which consisted of the following steps:

1.  To download the latest Go for Pi 4, run:
```sh
> wget https://go.dev/dl/go1.17.5.linux-armv6l.tar.gz
```
2. Next, we'll extract it into `/usr/local/` so it is in our `$PATH`
```sh
> sudo tar -C /usr/local -xzf go1.17.5.linux-armv6l.tar.gz
```
3. To use the newly installed Go binaries, add the following lines to your `~/.bashrc`:
```sh
PATH=$PATH:/usr/local/go/bin
GOPATH=$HOME/golang
```
4. With Go install, we can install the Pixlet depdendencies:
```sh
> sudo apt update && sudo apt install git libwebp-dev -y
```
5. Now, clone the Pixlet source code:
```sh
> git clone https://github.com/tidbyt/pixlet
```
6. And finally, build from source:
```sh
> cd pixlet && make build to build Pixlet
```
7. Move the built pixlet binary to /usr/local/bin (which is in the $PATH):
```sh
> mv pixlet /usr/local/bin/