Contributing to LibEMP is very easy, comment on an issue that you want to work on it, or create one for a feature you'd like to add. We're not super particular about the format in which you structure your issue, except that it should be clear and to the point. If an example is necessary, link to a Gist rather than place it in the issue.

## Erlang Environment Setup

If you've never developed with Erlang before, we have a chance to bias you! Here's a **_"quick"_** way to get up and running; namely launch KERL [1] to install the Erlang version of your choice and build it for your machine, then pull the Erlang packages you want and set up your path to build! In short:

```
$ mkdir ~/bin
$ cd ~/bin
$ curl -O https://raw.githubusercontent.com/kerl/kerl/master/kerl
$ chmod +x kerl
$ kerl update releases
$ kerl build 18.3 r18b3 # Will take a while, go grab a snack :)
$ kerl install r18b3 ~/bin/erls/r18b3
$ mkdir ~/my_workspace
$ cd ~/my_workspace
$ git clone https://github.com/dstar4138/libemp.git
$ cd libemp
$ ~/bin/erls/r18b3/activate # Or add this to your shell's RC file.
$ make
```

This is a linux/mac centric approach, if you are on any other OS/Platform, Erlang-Solutions [2] provides a good number of pre-built packages.

[1] - https://github.com/kerl/kerl
[2] - https://www.erlang-solutions.com/resources/download.html