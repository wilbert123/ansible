- ansible-config list #lists all configurations
- ansible-cofig view  #shows the current config file
- ansible-config dump #shows the current settings
```
Ejemplo: 
export ANSIBLE_GATHERING=explicit
ansible-config dump | grep GATHERING 
DEFAULT_GATHERING(env: ANSIBLE_GATHERING)= explicit
```
