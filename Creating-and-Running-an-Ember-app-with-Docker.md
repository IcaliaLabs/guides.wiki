# Creating an Ember app with Docker

(Yeah, you didn't knew this can be done...)

I should also note that this exact process applies for any nodejs app.

## No more caveats

File watching for changes on OSX and Windows was a minor issue a few months back. Not an issue today, as Docker for Mac and Docker for Windows allows inotify on files to work :)

## 1: Create the ember app

We'll use ember-cli as it is the absolute best way to develop an ember app.

### 1.1: Our development image

Since we need a bunch of software prior to be able to actually do something with ember, we'll start off generating a development image with Docker first. Create a file called `dev.Dockerfile`, which will build over the official node image:

```Dockerfile
# 1: Use node 6.4.0 as base:
FROM node:6.4.0

# 2: We'll set the application path as the working directory
WORKDIR /usr/src/app

# 3: We'll add the app's binaries path to $PATH:
ENV HOME=/usr/src/app PATH=/usr/src/app/bin:$PATH

# 4: Install ember-cli and friends:
RUN set -ex \
  && npm install -g ember-cli \
  && npm install -g bower \
  && npm install -g phantomjs-prebuilt \
  && npm install -g check-dependencies

# 5: Install watchman:
RUN set -ex \
  && export WATCHMAN_VERSION=4.6.0 \
  && curl -SL "https://github.com/facebook/watchman/archive/v${WATCHMAN_VERSION}.tar.gz" | tar -xz -C /tmp/ \
  && cd /tmp/watchman-${WATCHMAN_VERSION} \
  && ./autogen.sh \
  && ./configure \
  && apt-get update && apt-get install -y --no-install-recommends python-dev \
  && make \
  && make install \
  && apt-get purge -y --auto-remove python-dev \
  && rm -rf /var/lib/apt/lists/* \
  && rm -rf /tmp/*
```

Once we have this, let's build the image using plain Docker. I recommend you run this on an empty folder, so we spend no time passing the folder contents into the build context:
```bash
docker build --pull --rm -t my-namespace/my-app:development -f dev.Dockerfile .
```