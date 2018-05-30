# List Of Helpful Homebrew Commands
` brew update `
 - The update command will update the local base of available packages and versions, to be able to know what is updatable

` brew outdated `
 - Tells you what is outdated and what will be can be _updated_

` brew upgrade `
 - It actually installs new version of outdated packages

` brew cleanup -n `
 - By default, brew keeps all versions of the software. This allows you to see what would be cleaned up

` brew cleanup `
 - Will remove all outdated packages

` brew cask cleanup `
 - Brew cask is a brew extension for GUI and binary packages, some software are installed with it for simplicity of updates. This cleanup is cache cleanup for unfinished download. So, disk space savior

`npm update -g`
 - Updates npm