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