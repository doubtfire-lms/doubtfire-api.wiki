# Table of Contents

<!-- TOC -->

- [Table of Contents](#table-of-contents)
- [PDF Generation Prerequisites](#pdf-generation-prerequisites)
- [Installing LaTeX](#installing-latex)
    - [For macOS with Homebrew Cask](#for-macos-with-homebrew-cask)
    - [For Linux with apt-get](#for-linux-with-apt-get)
        - [Check your PATH for Linux and macOS](#check-your-path-for-linux-and-macos)
    - [For Docker](#for-docker)

<!-- /TOC -->

# PDF Generation Prerequisites

PDF generation requires [LaTeX](https://en.wikipedia.org/wiki/LaTeX) to be installed. If you do not install LaTeX and execute the `submission:generate_pdfs` task, you will encounter errors.

Install LaTeX on your platform before running this task. We suggest using [TeXLive](https://www.tug.org/texlive/) to install LaTeX. Please ensure you download and install a TeXLive distribution **from 2016 onwards**.

# Installing LaTeX

## For macOS with Homebrew Cask

```
$ brew cask install mactex
```

For macOS without Homebrew, download and install the [MacTeX distribution](http://www.tug.org/mactex/mactex-download.html).

A note especially for macOS users who have installed LaTeX under El Capitan, your installation will be under `/Library/TeX/texbin`. This **needs to be added to the `PATH`**:

```
$ echo "export PATH=$PATH:/Library/TeX/texbin" >> ~/.bashrc
```

or, if using zsh:

```
$ echo "export PATH=$PATH:/Library/TeX/texbin" >> ~/.zshrc
```

Refer to [this artcile](http://www.tug.org/mactex/elcapitan.html) for more about MacTeX installs on El Capitan.

## For Linux with apt-get

```
$ apt-get install texlive-full
```

### Check your PATH for Linux and macOS

After installing LaTeX, you must ensure the following are listed on the `PATH`:

```
$ which convert
/usr/local/bin/convert
$ which pygmentize
/usr/local/bin/pygmentize
$ which pdflatex
/Library/TeX/texbin/pdflatex
```

If any of the following are not found, then you will need to double check your installation and ensure the binaries are on the `PATH`. If they are not installed correctly, refer to the install native tools section for [macOS](#4-install-native-tools) and [Linux](#4-install-native-tools-1) and ensure the native tools are installing properly.

## For Docker

By default, LaTeX is not installed within the Doubtfire API container to save time and space.

Should you need to install LaTeX within the container run:

```
$ docker-compose -p doubtfire run api "bash -c 'apt-get update && apt-get install texlive-full'"
```
