# Getting Started
The .gitpod.yml file is responsible for configuring your workspace in gitpod. A reference can be found [here](https://www.gitpod.io/docs/references/gitpod-yml)

## Getting Started
1. In Gitpod, open the Github repository where your docker image resides
2. In the gitpod terminal type `gp init` to generate a .gitpod.yml file

the default file should look something like this: 
```
# List the start up tasks. Learn more https://www.gitpod.io/docs/config-start-tasks/
tasks:
  - init: echo 'init script' # runs during prebuild
    command: echo 'start script'

# List the ports to expose. Learn more https://www.gitpod.io/docs/config-ports/
ports:
  - port: 3000
    onOpen: open-preview
```

Use this as a base for your .gitpod.yml file