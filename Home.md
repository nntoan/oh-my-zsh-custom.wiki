```
plugins=(git debian encode64 extract superb-aliases node npm ruby rails gem python pip perl zsh_reload wd)

# User configuration

export PATH="/srv/users/serverpilot/bin:/opt/sp/bin:/opt/sp/php5.6/bin:/opt/sp/apache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games"
# export MANPATH="/usr/local/man:$MANPATH"

umask 022
source $ZSH/oh-my-zsh.sh
source $ZSH/custom/iterm2_shell_integration.zsh
```