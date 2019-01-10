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
$ aws ecr get-login --no-include-email --region ap-southeast-2
```
- Run the `docker login` command that was returned in the previous step 
```
Login Succeeded
```
- Choose a docker image which was built successfully
```
$ docker images
```
- tag your image with a keyword (For example, latest) so you can push the image to this repository
```
$ docker tag sample-nodejs-app:latest 559908478199.dkr.ecr.us-east-2.amazonaws.com/sample-nodejs-app:latest
```
- Run the following command to push this image to your newly created AWS repository
```
$ docker push 559908478199.dkr.ecr.us-east-2.amazonaws.com/sample-nodejs-app:latest
```

## Create a new task definition
Select ECS and set a task name and use the following steps
- Add Container: sample-nodejs-app (the one we pushed).
- Image: the URL to your container. Mine is 559908478199.dkr.ecr.us-east-2.amazonaws.com/sample-nodejs-app
- Soft limit: 512
- Map 80 (host) to 5000 (container) for sample-nodejs-app
- Env Variables:
`NODE_ENV: production`

## Create a Cluster
A cluster is the place where AWS containers run. They use configurations similar to EC2 instances. Define the following:

- Cluster name: demo-nodejs-app-cluster
- EC2 instance type: t2.micro
- Number of instances: 1
- EBS storage: 22
- Key pair: None
- VPC: New

When the process is complete, you may choose to click on “View cluster.”

## Create a service to run it
Go to Task Definition > click demo-nodejs-app > click on the latest revision.

Inside of the task definition, click on the actions dropdown and select Create servcie use the following:

- Launch type: EC2
- Service name: demo-nodejs-app-service
- Number of tasks: 1
- Skip through options and click Create service and View service.

You’ll see its status as PENDING. Give it a little time and it will indicate RUNNING.

Go to Cluster (through a link from the service we just created) > EC2 instances > Click on the container instance to reveal the public DNS.

Visit the public DNS to view our app!

## CD using Bitbucket Pipeline to Amazon ECS
https://medium.com/thomas-strohmeier/how-to-setup-a-continuous-deployment-to-amazon-ecs-with-bitbucket-pipeline-f1931a078f67

https://confluence.atlassian.com/bitbucket/deploy-to-amazon-ecs-892623902.html

## References
https://medium.freecodecamp.org/how-to-deploy-a-node-js-application-to-amazon-web-services-using-docker-81c2a2d7225b

https://aws.amazon.com/cli/

https://pip.pypa.io/en/stable/installing/

https://stackoverflow.com/questions/9780717/bash-pip-command-not-found

https://docs.aws.amazon.com/cli/latest/userguide/install-macos.html#awscli-install-osx-pip