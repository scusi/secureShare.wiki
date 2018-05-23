This site will guide you through the setup process for a secureShare server as hidden onion service

## install tor

First of all you need to install tor on your machine where the hidden service should run.
How to do that for your system can be found within the tor documentation.
* https://www.torproject.org/docs/debian.html.en
* https://www.torproject.org/docs/tor-doc-osx.html.en

## configure secureShareServer

create a tor.yml file with the following content:

```
listenaddr: "127.0.0.1:9999"
datadir: "data"
usersfile: "users.yml"
certfile: ""
keyfile: ""
datadir: "data"
usersfile: "users.yml"
```
 
## configure a hidden service on your tor instance

https://www.torproject.org/docs/tor-onion-service.html.en

Basically you have to add two lines to your torrc file like the following ones:

```
HiddenServiceDir /var/lib/tor/hidden_secureShare/
HiddenServicePort 80 127.0.0.1:9999
```
restart tor after you changed the torrc file.

Your hidden service url can be found at `/var/lib/tor/hidden_secureShare/hostname` after configuring and restarting tor as described above.

## run secureShareServer

./secureShareServer -conf tor.yml

