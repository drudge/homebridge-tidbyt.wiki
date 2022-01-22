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

1.  To download the latest stable Go for 32-bit arm, run:
```sh
> curl -L https://golang.org/dl/$(curl -s https://api.github.com/repos/golang/go/git/matching-refs/tags/go | grep '/ref' | sed -e '/beta/ d' -e '/rc/ d' -e 's/.*\(go[0-9.]*\).*/\1/' | tail -1).linux-armv6l.tar.gz | sudo tar -xzC /usr/local
```
2. With Go install, we can install the Pixlet depdendencies:
```sh
> sudo apt update && sudo apt install git libwebp-dev -y
```
3. Now, clone the Pixlet source code:
```sh
> git clone https://github.com/tidbyt/pixlet
```
4. And finally, build from source:
```sh
> cd pixlet && PATH=$PATH:/usr/local/go/bin GOPATH=$HOME/golang make build
```
5. Move the built pixlet binary to /usr/local/bin (which is in the $PATH):
```sh
> sudo mv pixlet /usr/local/bin/