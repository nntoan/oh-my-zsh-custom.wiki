```bash
# Would you like to use another custom folder than $ZSH/custom?
ZSH_CUSTOM=/srv/users/serverpilot/.oh-my-zsh-custom

# Which plugins would you like to load? (plugins can be found in ~/.oh-my-zsh/plugins/*)
# Custom plugins may be added to ~/.oh-my-zsh/custom/plugins/
# Example format: plugins=(rails git textmate ruby lighthouse)
# Add wisely, as too many plugins slow down shell startup.
plugins=(git debian encode64 extract superb-aliases node npm ruby rails gem python pip perl zsh_reload wd)

# User configuration

export PATH="/srv/users/serverpilot/bin:/opt/sp/bin:/opt/sp/php5.6/bin:/opt/sp/apache/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games"
# export MANPATH="/usr/local/man:$MANPATH"

umask 022
source $ZSH/oh-my-zsh.sh
source $ZSH_CUSTOM/iterm2_shell_integration.zsh
```