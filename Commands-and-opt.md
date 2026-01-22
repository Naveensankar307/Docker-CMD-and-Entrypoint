ENTRYPOINT vs CMD

ENTRYPOINT: It cannot be overridden, It only appends the value, we can overwrite it by an option --entrypoint

FROM alpine
ENTRYPOINT [ "echo", "Hello from ENTRYPOINT" ]

docker image build -t entrypoint:1 -f Dockerfile.ent . 

docker container run entrypoint:1  "Bye from Entrypoint"
Hello from ENTRYPOINT Bye from Entrypoint

entrypoint overwrite

--entrypoint string                Overwrite the default ENTRYPOINT
                                         of the image

docker container run --entrypoint echo entrypoint:1 "Override the default value"
Override the default value

Entrypoint realtime usecase:

FROM ubuntu:latest
RUN apt-get update && apt-get upgrade -y
ENTRYPOINT [ "apt", "install", "-y", "curl" ]

docker container run entrypoint:realtime git net-tools tree


CMD: it can be overridden

FROM alpine
CMD [ "echo", "Hello from CMD" ]

docker image build -t cmdex:1 -f Dockerfile.cmdex .

docker container run cmdex:1 echo "Bye from CMD"
Bye from CMD

docker container run cmdex:1 echo "Override"    
Override

CMD realtime usecase:

FROM ubuntu:latest
RUN apt-get update && apt-get upgrade -y
CMD [ "apt", "install", "-y", "git" ]

not overwriting:

docker container run cmdrealtime:1 

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  adduser ca-certificates git-man krb5-locales less libbrotli1 libbsd0
  libcbor0.10 libcurl3t64-gnutls libedit2 liberror-perl libexpat1 libfido2-1
  libgdbm-compat4t64 libgdbm6t64 libgssapi-krb5-2 libk5crypto3 libkeyutils1
  libkrb5-3 libkrb5support0 libldap-common libldap2 libnghttp2-14
  libperl5.38t64 libpsl5t64 librtmp1 libsasl2-2 libsasl2-modules
  libsasl2-modules-db libssh-4 libx11-6 libx11-data libxau6 libxcb1 libxdmcp6
  libxext6 libxmuu1 netbase openssh-client openssl patch perl
  perl-modules-5.38 publicsuffix xauth
Suggested packages:
  liblocale-gettext-perl cron quota ecryptfs-utils gettext-base git-daemon-run
  | git-daemon-sysvinit git-doc git-email git-gui gitk gitweb git-cvs
  git-mediawiki git-svn gdbm-l10n krb5-doc krb5-user
  libsasl2-modules-gssapi-mit | libsasl2-modules-gssapi-heimdal
  libsasl2-modules-ldap libsasl2-modules-otp libsasl2-modules-sql keychain
  libpam-ssh monkeysphere ssh-askpass ed diffutils-doc perl-doc
  libterm-readline-gnu-perl | libterm-readline-perl-perl make
  libtap-harness-archive-perl
The following NEW packages will be installed:

Override:

docker container run cmdrealtime:1 apt install -y vim

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  libexpat1 libgpm2 libpython3.12-minimal libpython3.12-stdlib
  libpython3.12t64 libreadline8t64 libsodium23 libsqlite3-0 media-types
  netbase readline-common tzdata vim-common vim-runtime xxd
Suggested packages:
  gpm readline-doc ctags vim-doc vim-scripts
The following NEW packages will be installed:
  libexpat1 libgpm2 libpython3.12-minimal libpython3.12-stdlib
  libpython3.12t64 libreadline8t64 libsodium23 libsqlite3-0 media-types
  netbase readline-common tzdata vim vim-common vim-runtime xxd
0 upgraded, 16 newly installed, 0 to remove and 0 not upgraded.
Need to get 16.3 MB of archives.
After this operation, 72.1 MB of additional disk space will be used.

