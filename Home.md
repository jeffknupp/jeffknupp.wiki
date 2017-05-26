# macOS

## Reindex Spotlight
https://support.apple.com/en-us/HT201716

# Tools
* ripgrep
* vim (macvim)
* httpie
* zsh
* prezto (fork)
* Vundle.Vim
* antigen
* vim keybindings for editing
* cmake
* iTerm(3)
* `hr` (python tool): allows you to add the equivalent of an `<hr/>` tag on your shell, which is useful for visually dividing the output of commands repeated over and over
* Alfred (mainly for clipboard history access)
* TeamViewer

# Homebrew packages installed
```
adns			docker-machine		glib			htop-osx		libksba			mercurial		pkg-config		szip
ansible			ed			gmp			icu4c			libmagic		mpfr			protobuf		terraform
ant			elasticsearch		gnu-indent		iftop			libpng			mysql			python			the_silver_searcher
apache-spark		ffmpeg			gnu-sed			irssi			libressl		nettle			python3			thrift
aspell			findutils		gnu-tar			jpeg			libssh2			node			rbenv			tmux
autoconf		fish			gnu-which		jq			libtasn1		npth			readline		tree
automake		fontconfig		gnupg			kops			libtiff			oniguruma		redis			vim
binutils		freetype		gnupg@1.4		kubernetes-cli		libtool			openssl			ripgrep			watch
bison			gawk			gnutls			lame			libunistring		openssl@1.1		ruby-build		watchman
boost			gd			go			legit			libusb			otto			rust			wdiff
buck			gdb			graphviz		leiningen		libvo-aacenc		p11-kit			sbt			webp
cgdb			gdbm			grep			libassuan		libyaml			packer			screen			wget
cloc			gettext			gzip			libevent		lzip			pandoc			sqlite			x264
cmake			gifsicle		haproxy			libffi			macvim			pcre			srcclr			xvid
cscope			git			hdf5			libgcrypt		maven			pcre2			sshfs			xz
diffutils		git-flow		hr			libgpg-error		mdbtools		pinentry		swagger-codegen		zsh
```

# Dotfiles
* .editrc
  `bind -v`
   `bind \\t rl_complete`
* .inputrc
  `set editing-mode vi`
* .vimrc
* .pgpass (passwords for postgres hosts/databases)
* .gitconfig (global git configuration)
* .ansible_pass (ansible vault password)

# SSH
* Create `~/.ssh/config` and add named `Host` entries with SSH config directives
* known_hosts: In AWS (and elsewhere), IP addresses are reused and, if you previously connected via SSH and the IP points to a new machine, you'll get an error about a MITM attack. Just delete the line the error message refers to in `~/.ssh/known_hosts`

# goo.gl URL Shortener
* **Add ".info" to the end of the url to get simple analytics.**