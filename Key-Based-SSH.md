# RW01 - 
## Generate a Keypair -
>     ssh-keygen -t rsa -b 4096 -C "jump box key" -f ~/.ssh/jump_key

# Jump - 
## Create Passwordless User -
>     sudo adduser --disabled-password --gecos "" yourname-jump

## Set up the .ssh Directory and authorized_keys for Created User - 
>     sudo mkdir -p /home/yourname-jump/.ssh
>     sudo touch /home/yourname-jump/.ssh/authorized_keys
>     sudo chmod 700 /home/yourname-jump/.ssh
>     sudo chmod 600 /home/yourname-jump/.ssh/authorized_keys
>     sudo chown -R yourname-jump:yourname-jump /home/yourname-jump/.ssh