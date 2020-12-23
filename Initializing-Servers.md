## Creating a new user with Root Privileges

[link to guide](https://www.liquidweb.com/kb/how-to-add-a-user-and-grant-root-privileges-on-ubuntu-16-04/)

### Takeaways
- `adduser <username>` will create a user with a home directory for you.
- `usermod -aG sudo <username>` will give that user sudo privileges. 
- You can verify that the new user by doing the following:
```
# Switch to the new user
su - <username>

# Verify that the new user is in the sudo user group
grep '^sudo' /etc/group
```
You should see `sudo:x:27:<username>`


## Save your ssh key on the server
- Create a temporary session on the server (This will log you in as root).
- [Create a user with sudo privileges](https://github.com/crazcalm/Notes/wiki/Initializing-Servers#creating-a-new-user-with-root-privileges)
- Switch to the newly create user
- If needed, generate ssh keys with the `ssh-keygen` command.
- Within the `.ssh/authorized_keys` file, add your public ssh key (`id_rsa.pub` from your client machine).
- Verify that you can ssh into the server (`ssh <username>@ip`).
- Log out of the server, and then log in again using `ssh-copy-id <username>@ip`
- Verify that you can log in without a password (`ssh <username>@ip`)

### ssh-copy-id
Uses locally available keys to authorize logins on a remote machine

## Programs to install
### sudo apt install list
- tmux
- htop
- sqlite3
- snapd ([Ubuntu snaps](https://snapcraft.io/install/snap-store/ubuntu#install))

### Python
Manage all python installations with pyenv

#### Pyenv
- List of system dependencies that should be installed can be found on the [installation wiki](https://github.com/pyenv/pyenv/wiki/Common-build-problems).
- [Pyenv installer](https://github.com/pyenv/pyenv-installer) command: `curl https://pyenv.run | bash`

### Rust
The [Rust website](https://www.rust-lang.org/tools/install) has the following install instructions.

`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

### Podman (Docker alternative)
Instructions for installation can be found on their [website](https://podman.io/getting-started/installation).

### Starship (Terminal Prompt)
- [website](https://starship.rs/)
- Install command: `curl -fsSL https://starship.rs/install.sh | bash`

### Vim
[Link to instructions](https://itsfoss.com/vim-8-release-install/)

#### Steps in Guide:
```
sudo add-apt-repository ppa:jonathonf/vim
sudo apt update
sudo apt install vim
```

#### Basic Vim Rustlang Setup
[Youtube video](https://www.youtube.com/watch?v=kaIFf2J-JSk) that goes over it.


### Node
Use [nvm](https://github.com/nvm-sh/nvm) (Node Version Manager) to manage Node

#### NVM
Go to the [github page](https://github.com/nvm-sh/nvm) and run the install curl script.

### Java
Instruction can be found [here](https://linoxide.com/ubuntu-how-to/install-java-ubuntu-20-04/).
```
sudo apt install default-jre
sudo apt install default-jdk
````

