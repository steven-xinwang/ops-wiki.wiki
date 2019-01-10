## Install Python and pip
```
$ brew reinstall python
$ python --version
```

```
$ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
$ python get-pip.py
$ pip --version
```

## Install AWS Command Line
```
$ pip install awscli
```

## Add awscli in the bash environment
```
$ nano ~/.bash_profile
```
Add the code below to the end of the file ~/.bash_profile
```
PATH="~/Library/Python/2.7/bin/:${PATH}"
export PATH
```
Enable the file
```
$ source ~/.bash_profile
```

Validate the aws command
```
$ aws --version
```

## Create Registry (ECR) and upload the app image to it

- Select the ECR and get start
- Config AWS credential
```
$ aws configure
AWS Access Key ID [None]: accesskey
AWS Secret Access Key [None]: secretkey
Default region name [None]: us-west-2
Default output format [None]:
```
- Create a new repository and enter a name
- Retrieve the Docker login command that you can use to authenticate your Docker client to your registry
```
aws ecr get-login --no-include-email --region ap-southeast-2
```
- Run the `docker login` command that was returned in the previous step 
```
Login Succeeded
```
- Choose a docker image which was built successfully
```
docker images
```
- tag your image with a keyword (For example, latest) so you can push the image to this repository
```
docker tag sample-nodejs-app:latest 559908478199.dkr.ecr.us-east-2.amazonaws.com/sample-nodejs-app:latest
```
- Run the following command to push this image to your newly created AWS repository
```
docker push 559908478199.dkr.ecr.us-east-2.amazonaws.com/sample-nodejs-app:latest
```



## References
https://medium.freecodecamp.org/how-to-deploy-a-node-js-application-to-amazon-web-services-using-docker-81c2a2d7225b

https://aws.amazon.com/cli/

https://pip.pypa.io/en/stable/installing/

https://stackoverflow.com/questions/9780717/bash-pip-command-not-found

https://docs.aws.amazon.com/cli/latest/userguide/install-macos.html#awscli-install-osx-pip