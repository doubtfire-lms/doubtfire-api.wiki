<!-- TOC -->

- [1. Install rbenv and ruby-build](#1-install-rbenv-and-ruby-build)
- [2. Install Postgres](#2-install-postgres)
- [3. Install native tools](#3-install-native-tools)
- [4. Install Doubtfire API dependencies](#4-install-doubtfire-api-dependencies)
- [5. Bundle resolutions](#5-bundle-resolutions)
    - [ruby-filemagic](#ruby-filemagic)
- [6. Create and populate Doubtfire](#6-create-and-populate-doubtfire)
    - [Database Population](#database-population)
- [PDF Generation Prerequisites](#pdf-generation-prerequisites)
    - [Installing LaTeX on macOS](#installing-latex-on-macos)

<!-- /TOC -->

# 1. Install rbenv and ruby-build

Install [rbenv](https://github.com/sstephenson/rbenv) and ruby-build:

```
$ cd ~
$ git clone git://github.com/sstephenson/rbenv.git .rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ exec $SHELL
$
$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
$ exec $SHELL
```

_note_: if you're using [Oh-My-Zsh](http://ohmyz.sh), add to your `.zshrc`:

```
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.zshrc
$ echo 'eval "$(rbenv init -)"' >> ~/.zshrc
$ echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.zshrc
```

Now install Ruby v2.3.1:

```
$ sudo apt-get install -y libreadline-dev
$ rbenv install 2.3.1
```

# 2. Install Postgres

Install [Postgres](http://www.postgresql.org/download/linux/):

```
$  sudo apt-get install postgresql \
                        postgresql-contrib \
                        libpq-dev
```

Ensure `pg_config` is on the `PATH`, and then login to Postgres. You will need to locate where `apt-get` has installed your  Postgres binary and add this to your `PATH`. You can use `whereis psql` for that, but ensure you add the directory and not the executable to the path

```
$ whereis pqsl

/usr/bin/psql

$ export PATH=/usr/bin:$PATH
$ sudo -u postgres createuser --superuser $USER
$ sudo -u postgres createdb $USER
$ psql
```

Create the Doubfire user the following at the Postgres prompt:

```
CREATE ROLE itig WITH CREATEDB PASSWORD 'd872$dh' LOGIN;
```

# 3. Install native tools

Install `imagemagick`, `libmagic` and `ghostscript`. You will also need to
install the Python `pygments` package:

```
$ sudo apt-get install ghostscript \
                       imagemagick \
                       libmagickwand-dev \
                       libmagic-dev \
                       python-pygments
```

# 4. Install Doubtfire API dependencies

Clone project and change your working directory to the api:

```
$ git clone https://github.com/doubtfire-lms/doubtfire-api.git
$ cd ./doubtfire-api
```

Comply with [DSTIL](https://github.com/dstil) best practices using DSTIL's [dotfiles](https://github.com/dstil/dotfiles) repo. Run the following command to install DSTIL's dotfiles.

```
$ curl -s https://raw.githubusercontent.com/dstil/dotfiles/master/bootstrap | bash
```

Restart your terminal so that you can run `dstil`:

```
$ exec $SHELL
$ which dstil
dstil: aliased to /Users/Fred/.dstil/current/sources/1/files/labcheck
```

Set up [overcommit](https://github.com/brigade/overcommit) and install hooks:

```
$ gem install overcommit
$ rbenv rehash
$ overcommit --install
$ dstil --sign
```

Then install Doubtfire API dependencies using [bundler](http://bundler.io):

```
$ gem install bundler
$ rbenv rehash
$ bundle install --without production
```

# 5. Bundle resolutions

You may encounter issues when trying to install bundle dependencies.

## ruby-filemagic

The `ruby-filemagic` gem cannot find `libmagic` libraries when compiling with native extensions:

```
Installing ruby-filemagic 0.6.0 with native extensions

Gem::Installer::ExtensionBuildError: ERROR: Failed to build gem native extension.

    /Users/[User]/.rbenv/versions/2.3.1/bin/ruby extconf.rb
checking for magic_open() in -lmagic... no
checking for magic.h... no
*** ERROR: missing required library to compile this module
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.
```

To resolve, add the following to your global bundle config:

```
$ bundle config build.ruby-filemagic --with-magic-include=/usr/local/include --with-magic-lib=/usr/lib
```

Then try installing dependencies again.

# 6. Create and populate Doubtfire

## Database Population

Whilst still in the Doubtfire API project root, execute:

```
$ rake db:create
```

You can choose to populate the database with some fake test data using:

```
$ rake db:populate
```
# PDF Generation Prerequisites

PDF generation requires [LaTeX](https://en.wikipedia.org/wiki/LaTeX) to be installed. If you do not install LaTeX and execute the `submission:generate_pdfs` task, you will encounter errors.

Install LaTeX on your platform before running this task. We suggest using [TeXLive](https://www.tug.org/texlive/) to install LaTeX. Please ensure you download and install a TeXLive distribution **from 2016 onwards**.

## Installing LaTeX on macOS

See:[Installing-LaTeX] (https://github.com/doubtfire-lms/doubtfire-api/wiki/Installing-LaTeX)