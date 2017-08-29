
# Tools
* aria2 (for use of multiple simultaneous connections when downloading large files, rather than `wget`)
    * https://github.com/aria2/aria2 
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
* `iftop` (gives about the only understandable format about how fast/much data is being sent to/from a connection I've found)
* TeamViewer
* [sandman](https://github.com/jeffknupp/sandman)/[sandman2](https://github.com/jeffknupp/sandman2)
* gdb
* jupyter (nee IPython) mostly for the better console (not the notebooks)
* PyCharm with vim keybindings (best vim emulation in any IDE I've seen. Only reason it's at all usable for me)
* Postgres.App (for easier postgres management on macOS
* `strace`
* `dmesg`
* `awk`, `sed`, `cut`, `uniq`, `tr`, `fmt`, `head`, `tail`, etc... i.e. [GNU coreutils](https//www.gnu.org/software/coreutils/)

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

# [Dotfiles](https://github.com/jeffknupp/dotfiles) 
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

# `git`

* `git checkout -` switches to the last branch you were on
* Super usefule git aliases defined in `prezto`'s git module (too big, so expand if you dare)

<details>

```
.zprezto/modules/git/alias.zsh
2:# Defines Git aliases.
30:alias g='git'
33:alias gb='git branch'
34:alias gbc='git checkout -b'
35:alias gbl='git branch -v'
36:alias gbL='git branch -av'
37:alias gbx='git branch -d'
38:alias gbX='git branch -D'
39:alias gbm='git branch -m'
40:alias gbM='git branch -M'
41:alias gbs='git show-branch'
42:alias gbS='git show-branch -a'
45:alias gc='git commit --verbose'
46:alias gca='git commit --verbose --all'
47:alias gcm='git commit --message'
48:alias gco='git checkout'
49:alias gcO='git checkout --patch'
50:alias gcf='git commit --amend --reuse-message HEAD'
51:alias gcF='git commit --verbose --amend'
52:alias gcp='git cherry-pick --ff'
53:alias gcP='git cherry-pick --no-commit'
54:alias gcr='git revert'
55:alias gcR='git reset "HEAD^"'
56:alias gcs='git show'
57:alias gcl='git-commit-lost'
60:alias gCl='git status | sed -n "s/^.*both [a-z]*ed: *//p"'
61:alias gCa='git add $(gCl)'
62:alias gCe='git mergetool $(gCl)'
63:alias gCo='git checkout --ours --'
64:alias gCO='gCo $(gCl)'
65:alias gCt='git checkout --theirs --'
66:alias gCT='gCt $(gCl)'
69:alias gd='git ls-files'
70:alias gdc='git ls-files --cached'
71:alias gdx='git ls-files --deleted'
72:alias gdm='git ls-files --modified'
73:alias gdu='git ls-files --other --exclude-standard'
74:alias gdk='git ls-files --killed'
75:alias gdi='git status --porcelain --short --ignored | sed -n "s/^!! //p"'
78:alias gf='git fetch'
79:alias gfc='git clone'
80:alias gfm='git pull'
81:alias gfr='git pull --rebase'
84:alias gg='git grep'
85:alias ggi='git grep --ignore-case'
86:alias ggl='git grep --files-with-matches'
87:alias ggL='git grep --files-without-matches'
88:alias ggv='git grep --invert-match'
89:alias ggw='git grep --word-regexp'
92:alias gia='git add'
93:alias giA='git add --patch'
94:alias giu='git add --update'
95:alias gid='git diff --no-ext-diff --cached'
96:alias giD='git diff --no-ext-diff --cached --word-diff'
97:alias gir='git reset'
98:alias giR='git reset --patch'
99:alias gix='git rm -r --cached'
100:alias giX='git rm -rf --cached'
103:alias gl='git log --topo-order --pretty=format:${_git_log_medium_format}'
104:alias gls='git log --topo-order --stat --pretty=format:${_git_log_medium_format}'
105:alias gld='git log --topo-order --stat --patch --full-diff --pretty=format:${_git_log_medium_format}'
106:alias glo='git log --topo-order --pretty=format:${_git_log_oneline_format}'
107:alias glg='git log --topo-order --all --graph --pretty=format:${_git_log_oneline_format}'
108:alias glb='git log --topo-order --pretty=format:${_git_log_brief_format}'
109:alias glc='git shortlog --summary --numbered'
112:alias gm='git merge'
113:alias gmC='git merge --no-commit'
114:alias gmF='git merge --no-ff'
115:alias gma='git merge --abort'
116:alias gmt='git mergetool'
119:alias gp='git push'
120:alias gpf='git push --force'
121:alias gpa='git push --all'
122:alias gpA='git push --all && git push --tags'
123:alias gpt='git push --tags'
124:alias gpc='git push --set-upstream origin "$(git-branch-current 2> /dev/null)"'
125:alias gpp='git pull origin "$(git-branch-current 2> /dev/null)" && git push origin "$(git-branch-current 2> /dev/null)"'
128:alias gr='git rebase'
129:alias gra='git rebase --abort'
130:alias grco='git rebase --continue'
131:alias gri='git rebase --interactive'
132:alias grs='git rebase --skip'
135:alias gR='git remote'
136:alias gRl='git remote --verbose'
137:alias gRa='git remote add'
138:alias gRx='git remote rm'
139:alias gRm='git remote rename'
140:alias gRu='git remote update'
141:alias gRp='git remote prune'
142:alias gRs='git remote show'
143:alias gRb='git-hub-browse'
146:alias gs='git stash'
147:alias gsa='git stash apply'
148:alias gsx='git stash drop'
149:alias gsX='git-stash-clear-interactive'
150:alias gsl='git stash list'
151:alias gsL='git-stash-dropped'
152:alias gsd='git stash show --patch --stat'
153:alias gsp='git stash pop'
154:alias gsr='git-stash-recover'
155:alias gss='git stash save --include-untracked'
156:alias gsS='git stash save --patch --no-keep-index'
157:alias gsw='git stash save --include-untracked --keep-index'
160:alias gS='git submodule'
161:alias gSa='git submodule add'
162:alias gSf='git submodule foreach'
163:alias gSi='git submodule init'
164:alias gSI='git submodule update --init --recursive'
165:alias gSl='git submodule status'
166:alias gSm='git-submodule-move'
167:alias gSs='git submodule sync'
168:alias gSu='git submodule foreach git pull origin master'
169:alias gSx='git-submodule-remove'
172:alias gws='git status --ignore-submodules=${_git_status_ignore_submodules} --short'
173:alias gwS='git status --ignore-submodules=${_git_status_ignore_submodules}'
174:alias gwd='git diff --no-ext-diff'
175:alias gwD='git diff --no-ext-diff --word-diff'
176:alias gwr='git reset --soft'
177:alias gwR='git reset --hard'
178:alias gwc='git clean -n'
179:alias gwC='git clean -f'
180:alias gwx='git rm -r'
181:alias gwX='git rm -rf'
```
</details>

# goo.gl URL Shortener
* *Add ".info" to the end of the url to get simple analytics.*

# GitHub
* Can add collapsible "details" pane for things like log output or stack traces (so they don't take up the entire comment or PR) using `<details>...</details>`

# Vim

* Create a series of increasing numbers: http://vim.wikia.com/wiki/Making_a_list_of_numbers

# macOS

## Reindex Spotlight (when new things not showing up)
https://support.apple.com/en-us/HT201716

## Restart Camera (when e.g. Photobooth says "no camera connected"

1. Quit all applications that are using the camera (for example Photo Booth, Skype, Google Hangouts webpage, etc).
1. `sudo killall VDCAssistant`