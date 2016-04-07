安装： https://docs.docker.com/engine/installation/mac/
配置container:   https://docs.docker.com/machine/get-started/


准备:
$ brew tap caskroom/cask  // 添加 Github 上的 caskroom/cask 库
$ brew install brew-cask  // 安装 brew-cask， 不用执行也可以下面的安装
$ brew cask install  VirtualBox // 安装 VirtualBox 
$ brew update && brew upgrade brew-cask && brew cleanup // 更新
(安装目录： /opt/homebrew-cask/Caskroom)


➜  ~ brew cask install virtualbox
==> Downloading http://download.virtualbox.org/virtualbox/5.0.16/VirtualBox-5.0.16-105871-OSX.dmg
######################################################################## 100.0%
==> Verifying checksum for Cask virtualbox
==> Running installer for virtualbox; your password may be necessary.
==> Package installers may write to any location; options such as --appdir are ignored.
==> installer: Package name is Oracle VM VirtualBox
==> installer: Upgrading at base path /
==> installer: The upgrade was successful.
🍺  virtualbox staged at '/opt/homebrew-cask/Caskroom/virtualbox/5.0.16-105871' (4 files, 88M)


brew update
brew tap homebrew/binary  （get from https://homebrew.bintray.com）

➜  ~ brew tap
homebrew/binary
homebrew/dupes
josegonzalez/php
tldr-pages/tldr
➜  ~ brew install docker -vvv
==> Downloading https://homebrew.bintray.com/bottles/docker-1.10.3.el_capitan.bottle.tar.gz
/usr/bin/curl -fLA Homebrew 0.9.5 (Ruby 2.0.0-645; OS X 10.11.3) https://homebrew.bintray.com/bottles/docker-1.10.3.el_capitan.bottle.tar.gz -C 0 -o /Library/Caches/Homebrew/docker-1.10.3.el_capitan.bottle.tar.gz.incomplete
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
100 3411k  100 3411k    0     0   324k      0  0:00:10  0:00:10 --:--:--  314k
==> Verifying docker-1.10.3.el_capitan.bottle.tar.gz checksum
==> Pouring docker-1.10.3.el_capitan.bottle.tar.gz
tar xvf /Library/Caches/Homebrew/docker-1.10.3.el_capitan.bottle.tar.gz
x docker/1.10.3/
x docker/1.10.3/AUTHORS
x docker/1.10.3/bin/
x docker/1.10.3/CHANGELOG.md
x docker/1.10.3/etc/
x docker/1.10.3/INSTALL_RECEIPT.json
x docker/1.10.3/LICENSE
x docker/1.10.3/NOTICE
x docker/1.10.3/README.md
x docker/1.10.3/share/
x docker/1.10.3/share/fish/
x docker/1.10.3/share/zsh/
x docker/1.10.3/share/zsh/site-functions/
x docker/1.10.3/share/zsh/site-functions/_docker
x docker/1.10.3/share/fish/vendor_completions.d/
x docker/1.10.3/share/fish/vendor_completions.d/docker.fish
x docker/1.10.3/etc/bash_completion.d/
x docker/1.10.3/etc/bash_completion.d/docker
x docker/1.10.3/bin/docker
==> Finishing up
ln -s ../../Cellar/docker/1.10.3/etc/bash_completion.d/docker docker
ln -s ../Cellar/docker/1.10.3/bin/docker docker
ln -s ../../../Cellar/docker/1.10.3/share/fish/vendor_completions.d/docker.fish docker.fish
ln -s ../../../Cellar/docker/1.10.3/share/zsh/site-functions/_docker _docker
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d

zsh completion has been installed to:
  /usr/local/share/zsh/site-functions
==> Summary
🍺  /usr/local/Cellar/docker/1.10.3: 10 files, 11.2M
➜  ~
➜  ~
➜  ~ docker -v
Docker version 1.10.3, build 20f81dd


➜  ~ brew install docker-machine -vvv
==> Downloading https://homebrew.bintray.com/bottles/docker-machine-0.6.0.el_capitan.bottle.tar.gz
/usr/bin/curl -fLA Homebrew 0.9.5 (Ruby 2.0.0-645; OS X 10.11.3) https://homebrew.bintray.com/bottles/docker-machine-0.6.0.el_capitan.bottle.tar.gz -C 0 -o /Library/Caches/Homebrew/docker-machine-0.6.0.el_capitan.bottle.tar.gz.incomplete
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
100 7336k  100 7336k    0     0   367k      0  0:00:19  0:00:19 --:--:--  277k
==> Verifying docker-machine-0.6.0.el_capitan.bottle.tar.gz checksum
==> Pouring docker-machine-0.6.0.el_capitan.bottle.tar.gz
tar xvf /Library/Caches/Homebrew/docker-machine-0.6.0.el_capitan.bottle.tar.gz
x docker-machine/0.6.0/
x docker-machine/0.6.0/bin/
x docker-machine/0.6.0/etc/
x docker-machine/0.6.0/INSTALL_RECEIPT.json
x docker-machine/0.6.0/etc/bash_completion.d/
x docker-machine/0.6.0/etc/bash_completion.d/docker-machine-prompt.bash
x docker-machine/0.6.0/etc/bash_completion.d/docker-machine-wrapper.bash
x docker-machine/0.6.0/etc/bash_completion.d/docker-machine.bash
x docker-machine/0.6.0/bin/docker-machine
==> Finishing up
ln -s ../../Cellar/docker-machine/0.6.0/etc/bash_completion.d/docker-machine-prompt.bash docker-machine-prompt.bash
ln -s ../../Cellar/docker-machine/0.6.0/etc/bash_completion.d/docker-machine-wrapper.bash docker-machine-wrapper.bash
ln -s ../../Cellar/docker-machine/0.6.0/etc/bash_completion.d/docker-machine.bash docker-machine.bash
ln -s ../Cellar/docker-machine/0.6.0/bin/docker-machine docker-machine
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
🍺  /usr/local/Cellar/docker-machine/0.6.0: 5 files, 36.8M


➜  ~ brew install docker-compose -vvv
==> Installing dependencies for docker-compose: libyaml
==> Installing docker-compose dependency: libyaml
==> Downloading https://homebrew.bintray.com/bottles/libyaml-0.1.6_1.el_capitan.bottle.tar.gz
/usr/bin/curl -fLA Homebrew 0.9.5 (Ruby 2.0.0-645; OS X 10.11.3) https://homebrew.bintray.com/bottles/libyaml-0.1.6_1.el_capitan.bottle.tar.gz -C 0 -o /Library/Caches/Homebrew/libyaml-0.1.6_1.el_capitan.bottle.tar.gz.incomplete
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  101k  100  101k    0     0  45212      0  0:00:02  0:00:02 --:--:-- 45233
==> Verifying libyaml-0.1.6_1.el_capitan.bottle.tar.gz checksum
==> Pouring libyaml-0.1.6_1.el_capitan.bottle.tar.gz
tar xvf /Library/Caches/Homebrew/libyaml-0.1.6_1.el_capitan.bottle.tar.gz
x libyaml/0.1.6_1/
x libyaml/0.1.6_1/include/
x libyaml/0.1.6_1/INSTALL_RECEIPT.json
x libyaml/0.1.6_1/lib/
x libyaml/0.1.6_1/LICENSE
x libyaml/0.1.6_1/README
x libyaml/0.1.6_1/lib/libyaml-0.2.dylib
x libyaml/0.1.6_1/lib/libyaml.a
x libyaml/0.1.6_1/lib/libyaml.dylib
x libyaml/0.1.6_1/lib/pkgconfig/
x libyaml/0.1.6_1/lib/pkgconfig/yaml-0.1.pc
x libyaml/0.1.6_1/include/yaml.h
==> Finishing up
ln -s ../Cellar/libyaml/0.1.6_1/include/yaml.h yaml.h
ln -s ../Cellar/libyaml/0.1.6_1/lib/libyaml-0.2.dylib libyaml-0.2.dylib
ln -s ../Cellar/libyaml/0.1.6_1/lib/libyaml.a libyaml.a
ln -s ../Cellar/libyaml/0.1.6_1/lib/libyaml.dylib libyaml.dylib
ln -s ../../Cellar/libyaml/0.1.6_1/lib/pkgconfig/yaml-0.1.pc yaml-0.1.pc
==> Summary
🍺  /usr/local/Cellar/libyaml/0.1.6_1: 7 files, 312.2K
==> Installing docker-compose
==> Downloading https://homebrew.bintray.com/bottles/docker-compose-1.6.2.el_capitan.bottle.tar.gz
/usr/bin/curl -fLA Homebrew 0.9.5 (Ruby 2.0.0-645; OS X 10.11.3) https://homebrew.bintray.com/bottles/docker-compose-1.6.2.el_capitan.bottle.tar.gz -C 0 -o /Library/Caches/Homebrew/docker-compose-1.6.2.el_capitan.bottle.tar.gz.incomplete
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:01 --:--:--     0
100  893k  100  893k    0     0   213k      0  0:00:04  0:00:04 --:--:--  358k
==> Verifying docker-compose-1.6.2.el_capitan.bottle.tar.gz checksum
==> Pouring docker-compose-1.6.2.el_capitan.bottle.tar.gz
tar xvf /Library/Caches/Homebrew/docker-compose-1.6.2.el_capitan.bottle.tar.gz
x docker-compose/1.6.2/
x docker-compose/1.6.2/bin/
x docker-compose/1.6.2/CHANGELOG.md
x docker-compose/1.6.2/etc/
x docker-compose/1.6.2/INSTALL_RECEIPT.json
x docker-compose/1.6.2/libexec/
x docker-compose/1.6.2/LICENSE
x docker-compose/1.6.2/README.md
x docker-compose/1.6.2/share/
x docker-compose/1.6.2/share/zsh/
x docker-compose/1.6.2/share/zsh/site-functions/
x docker-compose/1.6.2/share/zsh/site-functions/_docker-compose
x docker-compose/1.6.2/libexec/bin/
x docker-compose/1.6.2/libexec/lib/
x docker-compose/1.6.2/libexec/vendor/
x docker-compose/1.6.2/libexec/vendor/bin/
x docker-compose/1.6.2/libexec/vendor/lib/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/_yaml.so
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports.ssl_match_hostname-3.4.0.2-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property-1.2.0-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty-0.4.1-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docopt-0.6.1-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docopt.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum34-1.0.4-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32-3.2.3_2-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/PyYAML-3.10-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/six-1.7.3-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/six.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/texttable-0.8.4-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/texttable.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket_client-0.32.0-py2.7.egg-info/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/composer.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/constructor.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/cyaml.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/dumper.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/emitter.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/error.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/events.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/loader.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/nodes.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/parser.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/reader.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/representer.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/resolver.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/scanner.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/serializer.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/yaml/tokens.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket_client-0.32.0-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket_client-0.32.0-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket_client-0.32.0-py2.7.egg-info/requires.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket_client-0.32.0-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket_client-0.32.0-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_abnf.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_app.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_core.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_exceptions.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_handshake.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_http.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_logging.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_socket.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_ssl_compat.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_url.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/_utils.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/cacert.pem
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/tests/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/tests/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/tests/data/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/tests/test_websocket.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/tests/data/header01.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/websocket/tests/data/header02.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/texttable-0.8.4-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/texttable-0.8.4-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/texttable-0.8.4-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/texttable-0.8.4-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/six-1.7.3-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/six-1.7.3-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/six-1.7.3-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/six-1.7.3-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/not-zip-safe
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/requires.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests-2.7.0-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/adapters.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/api.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/auth.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/cacert.pem
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/certs.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/compat.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/cookies.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/exceptions.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/hooks.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/models.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/sessions.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/status_codes.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/structures.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/utils.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/_collections.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/connection.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/connectionpool.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/contrib/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/exceptions.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/fields.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/filepost.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/poolmanager.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/request.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/response.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/connection.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/request.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/response.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/retry.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/ssl_.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/timeout.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/util/url.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/ordered_dict.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/six.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/ssl_match_hostname/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/ssl_match_hostname/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/packages/ssl_match_hostname/_implementation.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/contrib/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/contrib/ntlmpool.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/urllib3/contrib/pyopenssl.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/big5freq.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/big5prober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/chardetect.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/chardistribution.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/charsetgroupprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/charsetprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/codingstatemachine.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/compat.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/constants.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/cp949prober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/escprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/escsm.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/eucjpprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/euckrfreq.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/euckrprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/euctwfreq.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/euctwprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/gb2312freq.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/gb2312prober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/hebrewprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/jisfreq.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/jpcntx.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/langbulgarianmodel.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/langcyrillicmodel.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/langgreekmodel.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/langhebrewmodel.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/langhungarianmodel.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/langthaimodel.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/latin1prober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/mbcharsetprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/mbcsgroupprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/mbcssm.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/sbcharsetprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/sbcsgroupprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/sjisprober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/universaldetector.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/requests/packages/chardet/utf8prober.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/PyYAML-3.10-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/PyYAML-3.10-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/PyYAML-3.10-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/PyYAML-3.10-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/entry_points.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/pbr.json
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/requires.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema-2.5.1-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/__main__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/_format.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/_reflect.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/_utils.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/_validators.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/_version.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/cli.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/compat.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/exceptions.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/schemas/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/validators.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/compat.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/test_cli.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/test_exceptions.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/test_format.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/test_jsonschema_test_suite.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/tests/test_validators.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/schemas/draft3.json
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/jsonschema/schemas/draft4.json
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32-3.2.3_2-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32-3.2.3_2-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32-3.2.3_2-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32-3.2.3_2-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32/_dummy_thread32.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32/functools32.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/functools32/reprlib32.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum34-1.0.4-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum34-1.0.4-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum34-1.0.4-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum34-1.0.4-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/doc/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/enum.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/LICENSE
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/README
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/test_enum.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/enum/doc/enum.rst
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docopt-0.6.1-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docopt-0.6.1-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docopt-0.6.1-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docopt-0.6.1-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty-0.4.1-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty-0.4.1-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty-0.4.1-py2.7.egg-info/requires.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty-0.4.1-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty-0.4.1-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty/io.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty/pty.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/dockerpty/tty.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/not-zip-safe
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/pbr.json
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/requires.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker_py-1.7.2-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/auth/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/client.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/constants.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/errors.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/ssladapter/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/tls.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/unixconn/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/version.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/decorators.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/ports/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/types.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/utils.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/ports/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/utils/ports/ports.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/unixconn/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/unixconn/unixconn.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/ssladapter/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/ssladapter/ssladapter.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/auth/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/auth/auth.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/build.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/container.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/daemon.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/exec_api.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/image.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/network.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/docker/api/volume.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property-1.2.0-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property-1.2.0-py2.7.egg-info/not-zip-safe
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property-1.2.0-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property-1.2.0-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/cached_property-1.2.0-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports.ssl_match_hostname-3.4.0.2-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports.ssl_match_hostname-3.4.0.2-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports.ssl_match_hostname-3.4.0.2-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports.ssl_match_hostname-3.4.0.2-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports/ssl_match_hostname/
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports/ssl_match_hostname/__init__.py
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports/ssl_match_hostname/LICENSE.txt
x docker-compose/1.6.2/libexec/vendor/lib/python2.7/site-packages/backports/ssl_match_hostname/README.txt
x docker-compose/1.6.2/libexec/vendor/bin/jsonschema
x docker-compose/1.6.2/libexec/vendor/bin/wsdump.py
x docker-compose/1.6.2/libexec/lib/python2.7/
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/dependency_links.txt
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/entry_points.txt
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/PKG-INFO
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/requires.txt
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/SOURCES.txt
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/docker_compose-1.6.2-py2.7.egg-info/top_level.txt
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/__init__.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/__main__.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/const.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/container.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/network.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/parallel.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/progress_stream.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/project.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/service.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/state.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/utils.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/volume.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/__init__.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/config.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/errors.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/fields_schema_v1.json
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/fields_schema_v2.0.json
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/interpolation.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/serialize.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/service_schema_v1.json
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/service_schema_v2.0.json
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/sort_services.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/types.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/config/validation.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/__init__.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/colors.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/command.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/docker_client.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/docopt_command.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/errors.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/formatter.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/log_printer.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/main.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/multiplexer.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/signals.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/utils.py
x docker-compose/1.6.2/libexec/lib/python2.7/site-packages/compose/cli/verbose_proxy.py
x docker-compose/1.6.2/libexec/bin/docker-compose
x docker-compose/1.6.2/etc/bash_completion.d/
x docker-compose/1.6.2/etc/bash_completion.d/docker-compose
x docker-compose/1.6.2/bin/docker-compose
==> Finishing up
ln -s ../../Cellar/docker-compose/1.6.2/etc/bash_completion.d/docker-compose docker-compose
ln -s ../Cellar/docker-compose/1.6.2/bin/docker-compose docker-compose
ln -s ../../../Cellar/docker-compose/1.6.2/share/zsh/site-functions/_docker-compose _docker-compose
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d

zsh completion has been installed to:
  /usr/local/share/zsh/site-functions
==> Summary
🍺  /usr/local/Cellar/docker-compose/1.6.2: 299 files, 2.7M
➜  ~


➜  ~ docker-machine create --driver virtualbox default
Running pre-create checks...
(default) No default Boot2Docker ISO found locally, downloading the latest release...
(default) Latest release for github.com/boot2docker/boot2docker is v1.10.3
(default) Downloading /Users/qloog/.docker/machine/cache/boot2docker.iso from https://github.com/boot2docker/boot2docker/releases/download/v1.10.3/boot2docker.iso...

➜  ~ docker-machine create --driver virtualbox default
Running pre-create checks...
(default) No default Boot2Docker ISO found locally, downloading the latest release...
(default) Latest release for github.com/boot2docker/boot2docker is v1.10.3
(default) Downloading /Users/qloog/.docker/machine/cache/boot2docker.iso from https://github.com/boot2docker/boot2docker/releases/download/v1.10.3/boot2docker.iso...
Error with pre-create check: "Get https://github-cloud.s3.amazonaws.com/releases/14930729/55a0f5b6-e6cb-11e5-8de1-bccb9ff5b17a.iso?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAISTNZFOVBIJMK3TQ%2F20160401%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20160401T003457Z&X-Amz-Expires=300&X-Amz-Signature=e2cf7af722ea7b460448709cd55ebcba8a749261f4b2558714584ec53fb8fb0c&X-Amz-SignedHeaders=host&actor_id=0&response-content-disposition=attachment%3B%20filename%3Dboot2docker.iso&response-content-type=application%2Foctet-stream: dial tcp 54.231.0.145:443: getsockopt: operation timed out"


➜  ~ docker-machine create --driver virtualbox default
Running pre-create checks...
Creating machine...
(default) Copying /Users/qloog/.docker/machine/cache/boot2docker.iso to /Users/qloog/.docker/machine/machines/default/boot2docker.iso...
(default) Creating VirtualBox VM...
(default) Creating SSH key...
(default) Starting the VM...
(default) Check network to re-create if needed...
(default) Found a new host-only adapter: "vboxnet0"
(default) Waiting for an IP...
Waiting for machine to be running, this may take a few minutes...
Detecting operating system of created instance...
Waiting for SSH to be available...
Detecting the provisioner...
Provisioning with boot2docker...
Copying certs to the local machine directory...
Copying certs to the remote machine...
Setting Docker configuration on the remote daemon...
Checking connection to Docker...
Docker is up and running!
To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: docker-machine env default


➜  ~ docker-machine env default
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.100:2376"
export DOCKER_CERT_PATH="/Users/qloog/.docker/machine/machines/default"
export DOCKER_MACHINE_NAME="default"
# Run this command to configure your shell:
# eval $(docker-machine env default)

➜  ~ export
Apple_PubSub_Socket_Render=/private/tmp/com.apple.launchd.fn0PFsjwIm/Render
DISPLAY=/private/tmp/com.apple.launchd.XhtbvKQYdL/org.macosforge.xquartz:0
DOCKER_CERT_PATH=/Users/qloog/.docker/machine/machines/default
DOCKER_HOST=tcp://192.168.99.100:2376
DOCKER_MACHINE_NAME=default
DOCKER_TLS_VERIFY=1


➜  ~ docker run busybox echo hello world
Unable to find image 'busybox:latest' locally
latest: Pulling from library/busybox
385e281300cc: Pull complete
a3ed95caeb02: Pull complete
Digest: sha256:4a887a2326ec9e0fa90cce7b4764b0e627b5d6afcb81a3f73c85dc29cea00048
Status: Downloaded newer image for busybox:latest
hello world



➜  ~ docker run -d -p 8000:80 nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
fdd5d7827f33: Pull complete
a3ed95caeb02: Pull complete
716f7a5f3082: Pull complete
7b10f03a0309: Pull complete
Digest: sha256:f6a001272d5d324c4c9f3f183e1b69e9e0ff12debeb7a092730d638c33e0de3e
Status: Downloaded newer image for nginx:latest
b7373f5cc1f63e0836a7e40fbe4d0f61cf5a538fe715b50ffa7d74376b9b0311


➜  ~ curl $(docker-machine ip default):8000
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
➜  ~ docker-machine ssh default
                        ##         .
                  ## ## ##        ==
               ## ## ## ## ##    ===
           /"""""""""""""""""\___/ ===
      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
           \______ o           __/
             \    \         __/
              \____\_______/
 _                 _   ____     _            _
| |__   ___   ___ | |_|___ \ __| | ___   ___| | _____ _ __
| '_ \ / _ \ / _ \| __| __) / _` |/ _ \ / __| |/ / _ \ '__|
| |_) | (_) | (_) | |_ / __/ (_| | (_) | (__|   <  __/ |
|_.__/ \___/ \___/ \__|_____\__,_|\___/ \___|_|\_\___|_|
Boot2Docker version 1.10.3, build master : 625117e - Thu Mar 10 22:09:02 UTC 2016
Docker version 1.10.3, build 20f81dd
docker@default:~$
docker@default:~$
docker@default:~$
docker@default:~$ ls
log.log





➜  cache docker ps
Cannot connect to the Docker daemon. Is the docker daemon running on this host?
➜  cache
➜  cache
➜  cache eval "$(docker-machine env default)"
➜  cache
➜  cache
➜  cache docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
➜  cache docker info
Containers: 2
 Running: 0
 Paused: 0
 Stopped: 2
Images: 2
Server Version: 1.10.3
Storage Driver: aufs
 Root Dir: /mnt/sda1/var/lib/docker/aufs
 Backing Filesystem: extfs
 Dirs: 14
 Dirperm1 Supported: true
Execution Driver: native-0.2
Logging Driver: json-file
Plugins:
 Volume: local
 Network: bridge null host
Kernel Version: 4.1.19-boot2docker
Operating System: Boot2Docker 1.10.3 (TCL 6.4.1); master : 625117e - Thu Mar 10 22:09:02 UTC 2016
OSType: linux
Architecture: x86_64
CPUs: 1
Total Memory: 996.1 MiB
Name: default
ID: HTQ3:ULCL:CZQU:ZK3S:H5J3:PV5V:3ALI:GPEQ:P7ZH:JBHP:ZEPD:AHZU
Debug mode (server): true
 File Descriptors: 11
 Goroutines: 21
 System Time: 2016-04-01T04:16:29.341418844Z
 EventsListeners: 0
 Init SHA1:
 Init Path: /usr/local/bin/docker
 Docker Root Dir: /mnt/sda1/var/lib/docker
Labels:
 provider=virtualbox


查看容器： docker ps -a
查看镜像： docker images

删除镜像时，如果镜像里有容器则无法删除， 需要先删除容器再删除镜像

问题：Cannot connect to the Docker daemon. Is the docker daemon running on this host?
解决：eval "$(docker-machine env default)"
