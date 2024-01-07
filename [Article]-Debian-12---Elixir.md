
In this article we will see how to install Elixir in Debian 12 using asdf vm.
Also available in Japanese https://qiita.com/clsource/items/41a6f0a6b45e50cc5dc0

## Why Debian 12?

Debian (GNU/Linux in general) allow us to use really old hardware. I managed to revive an old Dell Latitude e430 (from 2007) and use the latest version of Erlang, Elixir and Firefox in it.

It's magical to use old machines and give them a new life, reducing the electronic waste and helping the planet.

### Installing Debian

Installing Debian is out of scope for this tutorial. But my recommendation is using an USB drive and
install it with `ext4` filesystem and `xfce4` desktop environment.

You can download it from the official [Debian Website](https://www.debian.org/distrib/) and write it using
[Balena Etcher](https://etcher.balena.io/) or similar tool.

## What is asdf?

[asdf is a tool version manager](https://asdf-vm.com/guide/introduction.html). All tool version definitions are contained within one file (.tool-versions) which you can check in to your project's Git repository to share with your team. _asdf_ ensures teams are using the exact same versions of tools, with support for many tools via a plugin system, and the simplicity and familiarity of being a single Shell script you include in your Shell config.

### Installing asdf

We will follow the [Getting Started Guide](https://asdf-vm.com/guide/getting-started.html).

First we need to install the dependencies for asdf. 

```shell
$ sudo apt install -y curl git
```

Now we install _asdf_

```shell
$ git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.13.1
```

And add the binaries to `.bashrc` environment. Please Check the guide for other environments beside _bash_.

you can use _vim_, _nano_, _emacs_ or your favorite editor.

```shell
$ vim ~/.bashrc
```

Add the following lines at the end of the file

```shell
. "$HOME/.asdf/asdf.sh"
. "$HOME/.asdf/completions/asdf.bash"
```

Now we can use 

```shell
$ source ~/.bashrc
```

to reload our environment and we can fetch the version for _asdf_

```shell
$ asdf --version
v0.13.1
```

## Install Erlang and Elixir

Some dependencies must be installed before compiling Erlang with _asdf_.

```shell
sudo apt install -y build-essential autoconf automake m4 libcurses5-dev libwxgtk3.2-dev libwxgtk-webview3.2-dev libgl1-mesa-dev libglu1-mesa-dev libpng-dev libssh-dev unixodbc-dev xsltproc fop libxml2-utils libncurses-dev openjdk-17-jdk
```

When the dependencies are installed we can procede to install erlang.

```sh
$ asdf plugin add erlang https://github.com/asdf-vm/asdf-erlang.git
$ asdf install erlang 25.3.2.7
$ asdf global erlang 25.3.2.7

```

and elixir

```sh
$ asdf plugin add elixir https://github.com/asdf-vm/asdf-elixir.git
$ asdf install elixir 1.15.7-otp-25
$ asdf global elixir 1.15.7-otp-25
```

Now we can use our beloved _elixir_ 

```sh
$ elixir -v
Elixir 1.15.7 (compiled with Erlang/OTP 25)
```

## Next Steps
Now you have all the required tools to program with Elixir.

- [Install Phoenix Framework Tools](https://hexdocs.pm/phoenix/up_and_running.html)
- [Install Postgres](https://github.com/smashedtoatoms/asdf-postgres)
- [Install Nodejs](https://github.com/asdf-vm/asdf-nodejs) (for installing JS deps in Phoenix)
- [Install Docker](https://docs.docker.com/engine/install/debian/)
- [Install Livebook](https://livebook.dev/)