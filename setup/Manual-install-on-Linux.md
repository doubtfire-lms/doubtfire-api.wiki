# Table of Contents

<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [1. Install rbenv and ruby-build](#1-install-rbenv-and-ruby-build)
- [2. Install Postgres](#2-install-postgres)
- [3. Install native tools](#3-install-native-tools)
- [4. Install Doubtfire API dependencies](#4-install-doubtfire-api-dependencies)
- [5. Create and populate Doubtfire](#5-create-and-populate-doubtfire)
- [6. Install LaTeX to generate PDFs](#6-install-latex-to-generate-pdfs)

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

# 5. Create and populate Doubtfire

Whilst still in the Doubtfire API project root, execute:

```
$ rake db:create
```

You can choose to populate the database with some fake test data using:

```
$ rake db:populate
```

# 6. Install LaTeX to generate PDFs

Follow the [[Generating PDFs]] guide to assist with installing LaTeX to generate PDFs. This step is optional unless you wish to generate PDF submissions.