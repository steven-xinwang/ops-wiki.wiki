## Start AWS Instance

Start a new AWS ec2 instance and save the pem file locally

## Enable port 22 for AWS Instance

Enable port 22 in security group. The default ubuntu root settings only watch port for SSH 

## Change key.pem Permissions
```
chmod 400 your-key.pem
```

## Connect to AWS via SSH
```
ssh -i path-to/your-key.pem ubuntu@ec2-xxx-xxx-xxx-xxx.ap-southeast-2.compute.amazonaws.com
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
```
id_rsa.pub contents
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDBGTO0tsVejssuaYR5R3Y/i73SppJAhme1dH7W2c47d4gOqB4izP0+fRLfvbz/tnXFz4iOP/H6eCV05hqUhF+KYRxt9Y8tVMrpDZR2l75o6+xSbUOMu6xN+uVF0T9XzKcxmzTmnV7Na5up3QM3DoSRYX/EP3utr2+zAqpJIfKPLdA74w7g56oYWI9blpnpzxkEd3edVJOivUkpZ4JoenWManvIaSdMTJXMy3MtlQhva+j9CgguyVbUkdzK9KKEuah+pFZvaugtebsU+bllPTB0nlXGIJk98Ie9ZtxuY3nCKneB+KjKiXrAvXUPCI9mWkYS/1rggpFmu3HbXBnWSUdf localuser@machine.local
```
Select the public key, and copy it to your clipboard.

To enable the use of SSH key to authenticate as the new remote user, you must add the public key to a special file in the user's home directory.

On the server, as the root user, enter the following command to temporarily switch to the new user (substitute your own user name):
```
$ su - [username]
```
Now you will be in your new user's home directory.

Create a new directory called .ssh and restrict its permissions with the following commands:
```
# mkdir ~/.ssh
# chmod 700 ~/.ssh
```
Now open a file in .ssh called authorized_keys with a text editor. We will use nano to edit the file:
```
$ nano ~/.ssh/authorized_keys
```
Now insert your public key (which should be in your clipboard) by pasting it into the editor.

Hit CTRL-x to exit the file, then y to save the changes that you made, then ENTER to confirm the file name.

Now restrict the permissions of the authorized_keys file with this command:
```
$ chmod 600 ~/.ssh/authorized_keys
```
Type this command once to return to the root user:
```
$ exit
```
Now your public key is installed, and you can use SSH keys to log in as your user.

## Enable Password Authentication

As root or your new sudo user, open the SSH daemon configuration:
```
$ sudo nano /etc/ssh/sshd_config
```
Find the line that specifies PasswordAuthentication, uncomment it by deleting the preceding #, then change its value to "no". It should look like this after you have made the change:
```
PasswordAuthentication yes
```
Here are two other settings that are important for key-only authentication and are set by default. If you haven't modified this file before, you do not need to change these settings:
```
PubkeyAuthentication yes
ChallengeResponseAuthentication no

# What ports, IPs and protocols we listen for
Port 62222
```
When you are finished making your changes, save and close the file using the method we went over earlier (CTRL-X, then Y, then ENTER).

Type this to reload the SSH daemon:
```
$ sudo systemctl reload sshd
```
Password authentication is now disabled. Your server is now only accessible with SSH key authentication.

## Test Log In
```
ssh [username]@your_server_ip -p 62222
```

## Install Nginx
```
sudo apt-get update
sudo apt-get install nginx
```
Test Nginx
```
systemctl status nginx
```
```
Output
● nginx.service - A high performance web server and a reverse proxy server
   Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
   Active: active (running) since Mon 2016-04-18 16:14:00 EDT; 4min 2s ago
 Main PID: 12857 (nginx)
   CGroup: /system.slice/nginx.service
           ├─12857 nginx: master process /usr/sbin/nginx -g daemon on; master_process on
           └─12858 nginx: worker process
```

## Set Up Nginx as a Reverse Proxy Server

Now that your application is running, and listening on localhost, you need to set up a way for your users to access it. We will set up the Nginx web server as a reverse proxy for this purpose.

In the prerequisite tutorial, we set up our Nginx configuration in the `/etc/nginx/sites-available/default` file. Open the file for editing:
```
. . .
    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
This configures the server to respond to requests at its root. Assuming our server is available at example.com, accessing https://example.com/ via a web browser would send the request to hello.js, listening on port `8080` at localhost.

Once you are done adding the location blocks for your applications, save and exit.

Make sure you didn't introduce any syntax errors by typing:
```
sudo nginx -t
```

Next, restart Nginx:
```
sudo service nginx restart
```

Assuming that your Node.js application is running, and your application and Nginx configurations are correct, you should now be able to access your application via the Nginx reverse proxy. Try it out by accessing your server's URL (its public IP address or domain name).

## Install Node.js

We will install the latest LTS release of Node.js, using the NodeSource package archives.

First, you need to install the NodeSource PPA in order to get access to its contents. Make sure you're in your home directory, and use curl to retrieve the installation script for the Node.js 6.x archives:
```
$ cd ~
$ curl -sL https://deb.nodesource.com/setup_6.x -o nodesource_setup.sh
```
You can inspect the contents of this script with nano (or your preferred text editor):
```
$ nano nodesource_setup.sh
```
And run the script under sudo:
```
$ sudo bash nodesource_setup.sh
```
The PPA will be added to your configuration and your local package cache will be updated automatically. After running the setup script from nodesource, you can install the Node.js package in the same way that you did above:
```
sudo apt-get install nodejs
```
The nodejs package contains the nodejs binary as well as npm, so you don't need to install npm separately. However, in order for some npm packages to work (such as those that require compiling code from source), you will need to install the build-essential package:
```
$ sudo apt-get install build-essential
```

insatll babal-node globally
```
npm install -g babel-cli
```

The Node.js runtime is now installed, and ready to run an application! Let's write a Node.js application.

## Create Sample Node.js Application
```
cd ~
nano hello.js
```
Insert the following code into the file. If you want to, you may replace the highlighted port, 8080, in both locations (be sure to use a non-admin port, i.e. 1024 or greater):
```
#!/usr/bin/env nodejs
var http = require('http');
http.createServer(function (req, res) {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('Hello World\n');
}).listen(8080, 'localhost');
console.log('Server running at http://localhost:8080/');
```
Now save and exit.

This Node.js application simply listens on the specified address (localhost) and port (8080), and returns "Hello World" with a 200 HTTP success code. Since we're listening on localhost, remote clients won't be able to connect to our application.

## Test Application

In order to test your application, mark hello.js executable:
```
$ chmod +x ./hello.js
```
And run it like so:
```
$ ./hello.js
```
```
Output
Server running at http://localhost:8080/
```
In order to test the application, open another terminal session on your server, and connect to localhost with curl:
```
$ curl http://localhost:8080
```
If you see the following output, the application is working properly and listening on the proper address and port:
```
Output
Hello World
```
If you do not see the proper output, make sure that your Node.js application is running, and configured to listen on the proper address and port.

Once you're sure it's working, kill the application (if you haven't already) by pressing Ctrl+C.

## Install Database

https://github.com/steven-xinwang/dev-wiki/wiki/Database-Postgres-&-Kenx

## Upload Node/Express Folder to Server and Config

Upload the folder and change to 755
```
$ sudo chmod -Rf 755 [your folder]
```

babel-node error fix
```
$ sudo npm install babel-node -g
```

only one babel-polyfill error, remove
```
import 'babel-polyfill'
```

Test the express app running on the server
```
$ babel-node ./server.js
```

## Install PM2
```
$ sudo npm install -g pm2
```

## Manage Application with PM2

Kill all existing node processes
```
killall -9 node
```

To make sure that your PM2 restarts when your server restarts
```
pm2 startup
```
To start your server, simply use pm2 to execute index.js.
```
pm2 start ./index.js
```
Finally, save the current running processes so they are run when PM2 restarts.
```
pm2 save
```
To list all processes use
```
pm2 ls
```
Your process will have a pretty generic name, something like index, which would be hard to differentiate if you had a few other microservices running on the server too. Let’s stop the process, remove it and start it back up with a nicer name.

```
# Use the number listed in pm2 ls
# to stop the daemon
pm2 stop index
# Remove it from the list
pm2 delete index
# Start it again, but give it a
# catchy name
pm2 start --interpreter babel-node tutorial/index.js --name “Tutorial”
```

Running PM2 using babel
```
pm2 start --interpreter babel-node ./server.js --name "Name"
pm2 save
```

## Testing 

Test your server and you should have your Node/Express App running.

## Set Timezone
```
$ sudo dpkg-reconfigure tzdata
```
Once open, just follow the screens to change the time zone.

## Debug

**502 gateway error**

Check ` proxy_pass http://localhost:8080; `

**babel-polyfill error**

Remove `import 'babel-polyfill'` in server.js

**auth error**

{"name":"error","length":95,"severity":"FATAL","code":"28P01","file":"auth.c","line":"288","routine":"auth_failed"}

Check postgres database connection in knexfile.js

## Refenrences

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-16-04

https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-2-5fbdea95f8a1

http://pm2.keymetrics.io/docs/tutorials/using-transpilers-with-pm2