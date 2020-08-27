This document describes how to install the necessary tools for this project's development.

Other important pages:

* [Linux: CLion Usage](https://github.com/ULC-Robotics/ULC_Robotics/wiki/Linux:-CLion-Usage)
* Linux: SmartGit Usage
* Linux: ROS Usage
* Linux: GitHub Actions, Pre-commit, and CI

# CLion

### Install Jetbrains Toolbox

Jetbrains Toolbox is an application for managing all Jetbrains products, including managing updates, multiple versions, and generation of necessary command line scripts / shortcuts.

Follow [these directions](https://www.jetbrains.com/help/clion/installation-guide.html#toolbox)

Once Jetbrains Toolbox is installed, open it and go to Toolbox App Settings by clicking on the 'nut' icon in the top-right of the Toolbox App.

* Expand `Shell Scripts`
* Enable `Generate shell scripts`
* Set the `Shell scripts location` to `/home/*USER*/bin` where `*USER*` is the name of the current user

### Install CLion

Find `Clion` in the Tools tab of Jetbrains Toolbox and click `Install`

# SmartGit

SmartGit is the preferred ULC Git Client; it is cross-platform so it can be used on Windows and Linux.

* Download the `deb` file using the `Debian Bundle` link at [SmartGit](https://www.syntevo.com/smartgit/download/)
* Follow the Debian Bundle Instructions from [here](https://www.syntevo.com/smartgit/download/#installation-instructions)
  * `sudo dpkg -i <smartgit*.deb>`

### Configure SmartGit

* Once SmartGit is up and running, you'll want to Configure the GitHub Integration so that SmartGit can access private ULC Repositories.  
  * [GitHub Integration](http://www.syntevo.com/doc/display/SG/GitHub+integration)
  * Note: There are multiple ways that users and applications can access your GitHub repositories:
    * Basic: This logs into GitHub using your `username` and `password`; this isn't secure and is being deprecated by GitHub on Nov 13, 2020
    * OAuth / Personal Access Tokens (HTTP): This is the direct replacement for Basic Authentication that uses Personal Access Tokens (PAT) generated on the GitHub website; the idea here is that each application should be given it's own PAT so that you can revoke any application from the GitHub website without having to reconfigure every application that you use.
    * SSH(SSH): The previous Authentication methods work via HTTP(S); applications can also log into GitHub using SSH and a generated SSH Key Private / Public pair. This is similar to Personal Access Tokens but is more directly supported by Linux so that once an SSH Key is registered tools like `git clone` etc can be used from the command-line automatically.

## Setting Up SSH Keys and GPG-Keys

### SSH Key
There are three steps to setting up Github SSH Key access:
* [Generate a Key](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) Note: During step three `> Enter a file in which to save the key (/home/you/.ssh/id_rsa):` you should change the filename to `/home/*USER*/.ssh/*GITHUB_SSH*` where *USER* is your computer's username and *GITHUB_SSH* is `github_yourgithubusername`
* [Adding your new SSH Key to Github](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)
* Configure SmartGit to use your ssh key 
  * Go to Edit->Preferences->Authentication
  * Add a repository: `Git:ssh://git@github.com` `private key: ~/.ssh/github_yourgithubusername`

### GPG Key

GPG Keys are used to sign your commits using a private key so that only you could have pushed the commit; this allows GitHub to mark all of your commits as `Verified` with a green checkmark indicating that you are known to be the author; this is more secure than just assuming anyone pushing changes with your username is you.

To Configure this there are three steps:
* [Generate a new GPG Key](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-gpg-key)
* [Adding a new GPG Key to GitHub](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-gpg-key-to-your-github-account)
* Adding GPG Key to Smart Git
  * In SmartGit go to the menu's Repository->Settings
  * Under 'Signing' set GPG Program to `/usr/bin/gpg2` (You may need to install gpg2: `sudo apt install gnupg2`)
  * Set 'Signing Key' to the email address you used during GPG Key Generation
  * Check the 'Sign all commits option
  * Click OK

# ROS

Current default ROS Distro used at ULC is `melodic` used on Ubuntu 18.04. To install ROS Melodic follow [ihese instructions](http://wiki.ros.org/melodic/Installation/Ubuntu).

# pre-commit hooks / clang-tidy / clang-format
To make sure that all commits to git follow the ULC Code Style / Guidelines, a configuration file for [pre-commit](https://pre-commit.com/) has been added.

> Note: Git can automatically run some scripts when a specific action is performed. These are called 'hooks' and one of the most widely used hooks is the 'pre-commit hook'; this is a way to run installed scripts before a commit is add to git. The scripts that are run usually automatically format the code and check for common errors using-static analysis, if errors are found the commit will not be allowed until the errors have been fixed.

> Normally the pre-commit hook scripts are written in bash and customized by users; to make it easier to utilize pre-commit hooks a tool was developed called `pre-commit` that can automatically run MANY different checks during pre-commit. The pre-commit tool must be installed on the computer, then it can be installed to each git repository; during installation into the repository it will look at the configuration file and install the required scripts.

The specific pre-commit hooks used have some dependencies; to install all dependencies run the following command:

```shell script
sudo apt-get install -y --no-install-recommends \
  python3-pip \
  python3-setuptools \
  python3-wheel \
  shellcheck \
  clang-format \
  clang-tidy \
  clang \
  git
```

To use pre-commit

* Install pre-commit: `pip install pre-commit`
  * To check if it is installed `pre-commit --version`
* To install to the repository:
  * `cd CTR_ObstacleAvoidance; pre-commit install`
* Pre-commit should automatically be run by SmartGit, but to run from the command line: `pre-commit`
 

# Docker

Some projects at ULC use Docker; if required it can be installed by following [these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04). Make sure to add your user to the docker permissions group so you don't have to preface commands with `sudo`