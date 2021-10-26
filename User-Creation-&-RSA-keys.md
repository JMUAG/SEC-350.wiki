## User Creation
- Type this in config mode: set system login user jahseem authentication plaintext-password *password*

## Key-Pair Creation
- Open up putty and get ssh-kkeygen -t rsa -C "jahseem"
- jahseem is going to be the name of the user
- set up a passphrase for the necessary key
- scp id_rsa.pub jahseem@10.0.17.118:/home/jahseem

## Load the Keys
- On fw01-jahseem, the account the key is for run:
    - loadkey jahseem id_rsa.pub 
    - id_rsa.pub is the public key which means that you can name this anything when you created the key. 
    - commit/save
    - ssh into fw01 and it will ask for the passphrase!