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
aws --version
```

## Create Registry (ECR) and upload the app image to it




## References
https://medium.freecodecamp.org/how-to-deploy-a-node-js-application-to-amazon-web-services-using-docker-81c2a2d7225b

https://aws.amazon.com/cli/

https://pip.pypa.io/en/stable/installing/