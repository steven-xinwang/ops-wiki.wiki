## Install Docker
https://hub.docker.com/editions/community/docker-ce-desktop-mac

## What we’ll be deploying

```
// create a new directory
mkdir sample-nodejs-app
// change to new directory
cd sample-nodejs-app
// Initialize npm
npm init -y
// install express
npm install express
// create an server.js file
touch server.js
```

Open server.js and paste the code below into it:
```
// server.js
const express = require('express')
const app = express()
app.get('/', (req, res) => {
    res.send('Hello world from a Node.js app!')
})
app.listen(5000, () => {
    console.log('Server is up on 5000')
})
```

Start the app with:
```
node server.js
```

Access it on http://localhost:3000. You should get Hello world from a Node.js app! displayed in your browser. The complete code is available on GitHub.

## Creating a Dockerfile

```
FROM node:8

# Create app directory
WORKDIR /usr/src/app

# Install app dependencies
# A wildcard is used to ensure both package.json AND package-lock.json are copied
# where available (npm@5+)
COPY package*.json ./

RUN npm install
# If you are building your code for production
# RUN npm install --only=production

# Bundle app source
COPY . .

EXPOSE 5000
CMD [ "npm", "start" ]
```

## .dockerignore file

```
node_modules
npm-debug.log
```

## Building your image

```
$ docker build -t <your username>/node-web-app .
```

show images
```
$ docker images
```

## Run the image
```
$ docker run -p 49160:5000 -d <your username>/node-web-app
```

Print the output of your app:
```
# Get container ID
$ docker ps

# Print app output
$ docker logs <container id>

# Example
Running on http://localhost:8080
```

If you need to go inside the container you can use the exec command:
```
# Enter the container
$ docker exec -it <container id> /bin/bash
```

## Test Image
To test your app, get the port of your app that Docker mapped:
```
$ docker ps

# Example
ID            IMAGE                                COMMAND    ...   PORTS
ecce33b30ebf  <your username>/node-web-app:latest  npm start  ...   49160->8080
```

In the example above, Docker mapped the 5000 port inside of the container to the port 49160 on your machine.
Test the endpoint using curl or Postman
```
$ curl -i localhost:49160

HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: text/html; charset=utf-8
Content-Length: 12
ETag: W/"c-M6tWOb/Y57lesdjQuHeB1P/qTV0"
Date: Mon, 13 Nov 2017 20:53:59 GMT
Connection: keep-alive

Hello world
```

## Stop Docker Image
At any moment, you can check running Docker containers by typing:
```
docker container ls
```

Finally, you can stop the container from running by:
```
docker stop {image-id}
```

## Save and Load Docker image
```
docker save 'dockerizeit/agent' > dk.agent.latest.tar
docker load dk.agent.latest.tar
```

## References
https://medium.freecodecamp.org/how-to-deploy-a-node-js-application-to-amazon-web-services-using-docker-81c2a2d7225b

https://nodejs.org/en/docs/guides/nodejs-docker-webapp/