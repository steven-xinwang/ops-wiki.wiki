## Start AWS Instance

## Enable port 22 for AWS Instance

## Change key.pem Permissions
```
chmod 400 your-key.pem
```

## Connect to AWS via SSH
```
ssh -i path-to/your-key.pem ubuntu@ec2-13-211-86-xxx.ap-southeast-2.compute.amazonaws.com
```

## Add a New Sudo User
Use the adduser command to add a new user to your system.
```
$ sudo adduser [username]
```

Root Privileges
```
$ sudo usermod -aG sudo [username]
```

## Add Public Key Authentication (Recommended)

The next step in securing your server is to set up public key authentication for your new user. Setting this up will increase the security of your server by requiring a private SSH key to log in.

**Generate a Key Pair**

If you do not already have an SSH key pair, which consists of a public and private key, you need to generate one. If you already have a key that you want to use, skip to the Copy the Public Key step.

To generate a new key pair, enter the following command at the terminal of your local machine (ie. your computer):
```
ssh-keygen
```

Assuming your local user is called "localuser", you will see output that looks like the following:
```
ssh-keygen output
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/localuser/.ssh/id_rsa):
```

Hit return to accept this file name and path (or enter a new name).

Next, you will be prompted for a passphrase to secure the key with. You may either enter a passphrase or leave the passphrase blank.

Note: If you leave the passphrase blank, you will be able to use the private key for authentication without entering a passphrase. If you enter a passphrase, you will need both the private key and the passphrase to log in. Securing your keys with passphrases is more secure, but both methods have their uses and are more secure than basic password authentication.

This generates a private key, id_rsa, and a public key, id_rsa.pub, in the .ssh directory of the localuser's home directory. Remember that the private key should not be shared with anyone who should not have access to your servers!

**Copy the Public Key**

After generating an SSH key pair, you will want to copy your public key to your new server. We will cover two easy ways to do this.

**Option 1: Use ssh-copy-id**

If your local machine has the ssh-copy-id script installed, you can use it to install your public key to any user that you have login credentials for.

Run the ssh-copy-id script by specifying the user and IP address of the server that you want to install the key on, like this:

```
$ ssh-copy-id sammy@your_server_ip
```

After providing your password at the prompt, your public key will be added to the remote user's .ssh/authorized_keys file. The corresponding private key can now be used to log into the server.

**Option 2: Manually Install the Key**

Assuming you generated an SSH key pair using the previous step, use the following command at the terminal of your local machine to print your public key (id_rsa.pub):

```
cat ~/.ssh/id_rsa.pub
```
This should print your public SSH key, which should look something like the following: