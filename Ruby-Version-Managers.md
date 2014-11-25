Depending on your Ruby installation you'll have to configure Prax so the correct Ruby version and environment is used when starting Prax itself, and then when starting your Ruby applications, which may use another environment.

Please take note that Ruby uses `bash` to start itself and your Rack applications. Keep that in mind if you want to use another version manager than listed below. Please feel free to add the configuration for other version managers, and to [open an issue](https://github.com/ysbaddaden/prax/issues) to discuss and fix an existing configuration.

Most of the time, just following the `bash` instructions for your version manager is enough.

## [chruby](https://github.com/postmodern/chruby)

Create a `.praxconfig` file in your `$HOME` with the following contents, then restart Prax:

```sh
source /usr/local/share/chruby/chruby.sh
source /usr/local/share/chruby/auto.sh
```

## [rbenv](https://github.com/sstephenson/rbenv)

Create a `.praxconfig` file in your `$HOME` with the following contents, then restart Prax:

```sh
export PATH="$HOME/.rbenv/bin:$PATH"
eval "$(rbenv init -)"
```

## [RVM](https://rvm.io/)

Create a `.praxconfig` file in your `$HOME` with the following contents, then restart Prax:

```sh
export rvm_path="$HOME/.rvm/"
source "$rvm_path/scripts/rvm"
cd $PWD
```

You'll also have to configure each project using `rvm env > .praxrc`

Read more in [#36](https://github.com/ysbaddaden/prax/issues/36), [#77](https://github.com/ysbaddaden/prax/issues/77) and [#91](https://github.com/ysbaddaden/prax/issues/91). You may also be interested by the [rvm](https://github.com/ysbaddaden/prax/branches/rvm) branch.

## [ry](https://github.com/jneen/ry/)

Create a `.praxconfig` file in your `$HOME` with the following contents, then restart Prax:

```sh
export PATH="$HOME/.local/bin:$PATH"
eval "$(ry setup)"
```

You'll also have to configure each project using `ry setup $MY_RUBY > .praxrc`