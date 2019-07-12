# Small, Sharp, Software Tools 
By: Brian Hogan
Notes: Amy Haddad

# Table of Contents
## Installing Software with the Package Manager
Each operating system has its own package manager. Debian and Ubuntu use the `apt` package manager, while Fedora and CentOS use `yum`.

If you’re on macOS, you don’t have a package manager installed. You should install Homebrew2 by following the directions on its official homepage.

If you’re using `apt`, you’ll use this command:
`sudo apt update`

If you’re using `yum`, the command is similar:
`sudo yum update`

And for macOS with Homebrew, you’ll use this command:
`brew update`

You don’t need the `sudo` command with Homebrew. Homebrew installs programs into a directory within the /usr/local directory, and during the Homebrew installation process, it modifies the permissions on that directory so your user has access to modify its contents.

**Install tree package**
For systems using apt, install it with the following command:
`sudo apt install tree`



