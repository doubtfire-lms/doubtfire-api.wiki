For macOS with Homebrew Cask, use:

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

# Check your PATH for Linux and macOS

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