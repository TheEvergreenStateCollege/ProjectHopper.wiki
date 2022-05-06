# Getting Started
The .gitpod.yml file is responsible for configuring your workspace in gitpod

## Minimum requirements
Open your project directory in a terminal and use `gp init` to generate a .gitpod.yml file

```image:
  file: .gitpod.Dockerfile

tasks:
  - name: <taskname>
    init: |
      <packages 
      to
      install>```
