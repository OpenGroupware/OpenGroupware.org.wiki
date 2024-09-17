The goal is to compile OGo against a current (2024) Ubuntu
w/ the included GNUstep-base library, and a current SOPE
version forked off the SOGo.nu SOPE fork.
(traditionally OGo would usually run against libFoundation,
 not GNUstep-base for reasons that do not matter anymore)

## Setting up a base environment Docker container

- TODO: Build an image w/ just the runtime libs,
  w/o headers (i.e. `-dev`) packages

### Basic Dev Setup Image

```
FROM ubuntu:noble

LABEL maintainer="Helge Heß <me@helgehess.eu>"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get -y -qq update
RUN apt-get -y -qq upgrade

RUN apt-get -y -qq install \
  libxml2-dev libldap2 libldap-dev libpq-dev libpq5 \
  libmemcached-dev libmemcached-tools libcurl4-openssl-dev \
  libcrypt-dev make libz-dev

RUN apt-get -y -qq install gobjc

RUN apt-get -y -qq install \
  gnustep-make \
  gnustep-base-runtime \
  libgnustep-base-dev
```

Sample build:
```
docker build \
  -t helje5/gnustep-base-devsetup:0.1.0 \
  -f Dockerfile \
  $PWD/empty-ctx \
docker images | grep helje5
```

### Image w/ some Dev Tools

Based on the image above, adds Emacs and other useful
tools.

```
FROM helje5/gnustep-base-dev:0.1.0

LABEL maintainer="Helge Heß <me@helgehess.eu>"

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get -y -qq install \
  emacs less tree file \
  sudo gosu gdb linux-tools-generic strace

RUN useradd -u 501 --create-home --shell /bin/bash developer
RUN adduser developer sudo
RUN adduser developer root
RUN chmod -R g+w /usr/local/

# SOPE tries to install stuff into this
RUN chmod -R g+w /usr/share/GNUstep

USER developer
WORKDIR /home/developer
```
