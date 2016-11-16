# Welcome to the Leimen wiki!

## Onboarding tools for researchers using devops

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

5. Log back onto the server to confirm that you do not need to supply a password. If it still asks for a password, manually copy the contents of your local `~/.ssh/id_rsa.pub` and _append_ to the server's `~/.ssh/authorized_keys` file.
