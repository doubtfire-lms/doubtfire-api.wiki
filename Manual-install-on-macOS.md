<!-- TOC -->

- [1. Install Homebrew and Homebrew Cask](#1-install-homebrew-and-homebrew-cask)
- [2. Install rbenv and ruby-build](#2-install-rbenv-and-ruby-build)
- [3. Install Postgres](#3-install-postgres)
- [4. Install native tools](#4-install-native-tools)
- [5. Install Doubtfire API dependencies](#5-install-doubtfire-api-dependencies)
- [6. Create and populate Doubtfire](#6-create-and-populate-doubtfire)
    - [Database Population](#database-population)
- [PDF Generation Prerequisites](#pdf-generation-prerequisites)
    - [Installing LaTeX on macOS](#installing-latex-on-macos)

<!-- /TOC -->

# 1. Install Homebrew and Homebrew Cask

Install [Homebrew](http://brew.sh) for easy package management, if you haven't already, as well as [Homebrew Cask](http://caskroom.io):

```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
$ brew install caskroom/cask/brew-cask
```

# 2. Install rbenv and ruby-build

Install [rbenv](https://github.com/sstephenson/rbenv) and ruby-build:

```
$ brew install ruby-build rbenv
```

Add the following to your `.bashrc`:

```
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
```

_or_, if you're using [Oh-My-Zsh](http://ohmyz.sh), add to your `.zshrc`:

```
$ echo 'eval "$(rbenv init -)"' >> ~/.zshrc
```

Now install Ruby v2.3.1:

```
$ rbenv install 2.3.1
```

# 3. Install Postgres

Install the [Postgres App](http://postgresapp.com):

```
$ brew cask install postgres --appdir=/Applications
```

Ensure `pg_config` is on the `PATH`, and then login to Postgres:

```
$ export PATH=/Applications/Postgres.app/Contents/Versions/9.4/bin:$PATH
$ psql
```

Create the Doubfire user the following at the Postgres prompt:

```
CREATE ROLE itig WITH CREATEDB PASSWORD 'd872$dh' LOGIN;
```

# 4. Install native tools

Install `imagemagick`, `libmagic` and `ghostscript` using Homebrew:

```
$ brew install imagemagick libmagic ghostscript
```

You will also need to install the Python `pygments` package:

```
$ sudo easy_install Pygments
```

# 5. Install Doubtfire API dependencies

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
$ bundle install --without production replica
```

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