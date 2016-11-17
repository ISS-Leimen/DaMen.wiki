### DigitalOcean Droplets

*Need computation muscle / remote storage for your research? This is for you.*


#### A. Obtaining an account
Inform us that you want a DigitalOcean (DO) account, and let us know your preferred username for DO. Once your account is created (e.g., `username`), you will get a message with your username (e.g., `username`) and password. Then, follow the following directions ASAP:

1. Log into your droplet account (e.g., `droplet.ip.addr`) from your local machine using:

 *`local$ `* `ssh username@droplet.ip.addr`.

 Enter your username/password when prompted.
1. Change your password immediately on the server using:

 *`server$ `* `passwd`.

1. To allow password-less login from your local unix machine, do the following:

 `<local>$ ssh-copy-id username@droplet.ip.addr`

 You will be asked to supply your password. This will copy your default SSH public-key (`~/.ssh/id_rsa`) to the DO server machine's server's `~/.ssh/authorized_keys` file.

1. Log back onto the server to confirm that you do not need to supply a password. If it still asks for a password, manually copy the contents of your local `~/.ssh/id_rsa.pub` and _append_ to the server's `~/.ssh/authorized_keys` file.


#### B. Using DigitalOcean Droplet
You may use DigitalOcean (DO) to do development, run scripts, and to store data.

1. Install RVM and Ruby (or other coding tools) on your personal account on DO
1. Use our external disk volume from `/mnt/volume-name`
  - Create a folder for your project
  - Give it appropriate permissions for your team


#### C. Integrate Droplet into your File System
You can access your droplet account from your local machine's file system (GUI file explorer/finder or command line)

1. Install SSHFS (SSH - File System) on your local machine:
  - Windows: [Win-SSHFS](https://github.com/Foreveryone-cz/win-sshfs/releases) (note: get latest stable version only)
  - Mac OS: [Fuse for MacOS + SSHFS](https://osxfuse.github.io)
1. Mounting your remote machine
  - [Mounting instructions](https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh) from DO
