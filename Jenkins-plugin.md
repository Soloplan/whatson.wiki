The Jenkins plugins allows to monitor build tasks on [Jenkins](https://jenkins.io/) build server.

## Configuration

The configuration options:
- **Address** - the build server address
- **Project name** - the project name. If necessary, it might contain the folders path if you're using plugins like [Folders](https://plugins.jenkins.io/cloudbees-folder)
- **Use Blue Ocean URL** - if set, opening the project page will be using a [Blue Ocean](https://jenkins.io/projects/blueocean/) UI URL. This feature has to be configured on Jenkins side. you might use [this](https://wiki.jenkins.io/display/JENKINS/Display+URL+API+Plugin) plugin. WhatsON simply adds */display/redirect* to standard project URL.