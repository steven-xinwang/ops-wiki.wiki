## Create an AWS EC2 instance
- save the private key

## Install nodejs and npm in EC2
For Ubuntu 16.04 run:
```
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

To check an installation run:
```
node -v
npm -v
```

## Install process manager pm2
PM2 is a beautiful production process manager for nodejs. It will observe, log and automatically restart your application if it fall. Run now:
```
sudo npm install -g pm2@latest
```

To enable auto start pm2 on reboot run:
```
pm2 startup
```

## Install git
```
sudo apt-get install git -y
```

If you haven't deploy git keys yet, you should run:
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

This command will generate private (/home/ubuntu/.ssh/id_rsa) and public (/home/ubuntu/.ssh/id_rsa.pub) key. Print public key:
```
cat /home/ubuntu/.ssh/id_rsa.pub
```

copy it clipboard and paste to gitlab (Repo settings / Tab "Repository" / Deploy Keys).
Check ssh access to repository:
```
ssh -T git@gitlab.com
```

On the question "The authenticity of host...?" answer "yes". If all is okay, you should see string like "Welcome to GitLab, yourUsername!".

## Install nginx
```
sudo apt-get install nginx -y
sudo rm /etc/nginx/sites-enabled/default
```

Open nginx config:
```
sudo nano /etc/nginx/sites-available/app
```

and replace it with:
```
upstream my_nodejs_upstream {
    server 127.0.0.1:5000;
    keepalive 64;
}

server {
    listen 80;
    server_name app;
    root /home/ubuntu/app;

    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_max_temp_file_size 0;
        proxy_pass http://my_nodejs_upstream/;
        proxy_redirect off;
        proxy_read_timeout 240s;
    }
}
```

Then restart Nginx
```
sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app
sudo systemctl restart nginx
# Note: for Ubuntu 14.x run instead: sudo service nginx restart
```

And check nginx status (it should be "active"):
```
sudo systemctl status nginx
```

## Configure deployment with Gitlab CI

## Create file ecosystem.config.jsin root directory of your project:
```
// Target server hostname or IP address
const TARGET_SERVER_HOST = process.env.TARGET_SERVER_HOST
  ? process.env.TARGET_SERVER_HOST.trim()
  : "";
// Target server username
const TARGET_SERVER_USER = process.env.TARGET_SERVER_USER
  ? process.env.TARGET_SERVER_USER.trim()
  : "";
// Target server application path
const TARGET_SERVER_APP_PATH = `/home/${TARGET_SERVER_USER}/omg-dashboard`;
// Your repository
const REPO = "git@gitlab.com:stevenomg/omg-dashboard.git";

module.exports = {
  /**
   * Application configuration section
   * http://pm2.keymetrics.io/docs/usage/application-declaration/
   */
  apps: [
    {
      name: "omg-dashboard",
      cwd: "server",
      script: "./server.js",
      exec_interpreter: "babel-node",
      exec_mode: "folk",
      env_development: {
        NODE_ENV: "development"
      },
      env_production: {
        NODE_ENV: "production",
        PORT: 5000
      }
    }
  ],

  /**
   * Deployment section
   * http://pm2.keymetrics.io/docs/usage/deployment/
   */
  deploy: {
    development: {
      user: TARGET_SERVER_USER,
      host: TARGET_SERVER_HOST,
      ref: "origin/master",
      repo: REPO,
      ssh_options: "StrictHostKeyChecking=no",
      path: TARGET_SERVER_APP_PATH,
      "post-deploy":
        "cd server && npm install && cd .." +
        " && pm2 startOrRestart ecosystem.config.js --env development" +
        " && pm2 save"
    },
    production: {
      user: TARGET_SERVER_USER,
      host: TARGET_SERVER_HOST,
      ref: "origin/master",
      repo: REPO,
      ssh_options: "StrictHostKeyChecking=no",
      path: TARGET_SERVER_APP_PATH,
      "post-deploy":
        "cd server && npm install && cd .." +
        " && pm2 startOrRestart ecosystem.config.js --env production" +
        " && pm2 save"
    }
  }
};
```

## Add secret variables in gitlab:
Go to gitlab.com -> Your project -> "Settings" -> "CI/CD" -> "Secret variables". Add some variables:

Variable	                  Description
TARGET_SERVER_HOST	          Target server host like 127.0.0.1 or your.host.com
TARGET_SERVER_USER	          SSH username for login. Example ubuntu
TARGET_SERVER_SECRET_KEY_BASE64	  Base64 encoded private RSA key to login target server. Make it protected

## Create file .gitlab-ci.yml in root directory of project:
```
image: keymetrics/pm2:6

stages:
  - deploy

deploy_prod:
  stage: deploy
  script:
    - echo "====== Deploy to production server ======"
    - apk update && apk upgrade
    - apk add git openssh bash
    - bash deploy/deploy.sh
  environment:
    name: deploying
  only:
  - master
```

## Deploy script
Create deploy folder and add deploy.sh
```
#!/bin/bash

# any future command that fails will exit the script
set -e

# Lets write the public key of our aws instance
eval $(ssh-agent -s)
echo "$TARGET_SERVER_SECRET_KEY_BASE64" | tr -d '\r' | ssh-add - > /dev/null

# ** Alternative approach
#echo -e "$TARGET_SERVER_SECRET_KEY_BASE64" > /home/ubuntu/.ssh/id_rsa
#chmod 600 /home/ubuntu/.ssh/id_rsa
# ** End of alternative approach

# disable the host key checking.
./deploy/disableHostKeyChecking.sh

echo "Test ssh connection"
ssh -T "ubuntu@$TARGET_SERVER_HOST"

# Delploy
echo "Setup tagget server directories"
pm2 deploy ecosystem.config.js production setup 2>&1 || true
echo "make deploy"
pm2 deploy ecosystem.config.js production update

# we have already setup the DEPLOYER_SERVER in our gitlab settings which is a
# comma seperated values of ip addresses.
#DEPLOY_SERVERS=$DEPLOY_SERVERS

# lets split this string and convert this into array
# In UNIX, we can use this commond to do this
# ${string//substring/replacement}
# our substring is "," and we replace it with nothing.
#ALL_SERVERS=(${DEPLOY_SERVERS//,/ })
#echo "ALL_SERVERS ${ALL_SERVERS}"

# Lets iterate over this array and ssh into each EC2 instance
# Once inside.
# 1. Stop the server
# 2. Take a pull
# 3. Start the server
#for server in "${ALL_SERVERS[@]}"
#do
#  echo "deploying to ${server}"
#  ssh ubuntu@${server} 'bash -s' < ./deploy/updateAndRestart.sh
#done
```

Create disableHostKeyChecking.sh
```
# This the the prompt we get whenever we ssh into the box and get the message like this
#
# The authenticity of the host 'ip address' cannot be verified....
#
# Below script will disable that prompt

# note ">>". It creates a file if it does not exits.
# The file content we want is below
#
# Host *
#   StrictHostKeyChecking no
#

# any future command that fails will exit the script
set -e
mkdir -p ~/.ssh
touch ~/.ssh/config
echo -e "Host *\n\tStrictHostKeyChecking no\n\n" >> ~/.ssh/config
```

## Site structure
app -> source -> server -> server.js

All Done!

## Reference
https://medium.com/@mattchewone/pm2-deployment-via-gitlab-ci-2f2c01e86c6c
https://gist.github.com/pjhl/4b8f813d9e9860ca8497f8042da4d86a
http://pm2.keymetrics.io/docs/usage/deployment/
https://github.com/Unitech/pm2/issues/3480
https://github.com/Unitech/pm2/issues/3192
https://github.com/Unitech/pm2/issues/1602